---
title: "Authorization bypass in Foreman’s personal access tokens, SSH keys, and mail notifications"
seoTitle: "Authorization bypass in Red Hat Satellite"
seoDescription: "Deep dive into CVE-2026-86322, CVE-2026-86323, and CVE-2026-86324: authorization bypasses in Red Hat Satellite and Foreman PAT, SSH key & mail APIs."
datePublished: 2026-12-13T09:24:22.755Z
cuid: cmxln0bdd000008lbau3zcocd
slug: authorization-bypass-in-red-hat-satellite
cover: https://cdn.hashnode.com/uploads/covers/641c1b0f429c76261884ee2d/edb2eae8-e144-4bf2-b76e-dbf3395d035f.png
ogImage: https://cdn.hashnode.com/uploads/og-images/641c1b0f429c76261884ee2d/53d30eba-469b-4289-8827-c0cdda4197c8.png
tags: opensource, security, developer, automation, hacking, redhat

---

Foreman’s API v2 exposes personal access tokens, SSH public keys, and mail subscriptions as nested resources under a user. The controllers that list and revoke those objects ask Foreman’s authorizer whether the caller may touch that parent user. The controllers that create them, for years, did not. They loaded the account with `User.find` on an id taken from the request, then enforced only the child permission: `create_personal_access_tokens`, `create_ssh_keys`, or `view_mail_notifications`.

That split is [CVE-2026-86322](https://www.cve.org/CVERecord?id=CVE-2026-86322), [CVE-2026-86323](https://www.cve.org/CVERecord?id=CVE-2026-86323), and [CVE-2026-86324](https://www.cve.org/CVERecord?id=CVE-2026-86324). All three are CWE-639, authorization bypass through a user-controlled key. Red Hat is the CNA. The flaws ship in the `foreman` package used by Red Hat Satellite and Satellite Capsule. They were fixed in the 12–13 November 2026 Satellite errata. Upstream, Adam Ruzicka wrote the patches in October 2026.

## How a nested user resource was supposed to be authorized

Foreman does not use a single gateway named “check access.” A nested API action is supposed to pass four separate layers.

1. **The route permission.** `Foreman::AccessControl` maps the controller action to a named permission. Calling the token create action requires `create_personal_access_tokens`. That check answers “may this session create tokens somewhere?” It does not answer “may this session create a token for user 17?”
2. **The parent scope.** Nested controllers implement `parent_resource_details`. `resource_scope` merges `User.authorized(<parent permission>)` for the user id in the path. Index, show, and destroy go through `resource_scope` or `find_resource`. A user outside the caller’s filter produces an empty collection or a not-found, even if `find_user` already loaded the row.
3. **The model callback.** `Authorizable#check_permissions_after_save` runs on save and asks the authorizer for `create_*` or `edit_*` on the record that was just written. For a token, that permission is about the token, not about the user who will own it.
4. **The self-service exception.** `User#editing_self?` lets a non-admin manage a short list of their own nested objects: their tokens, their SSH keys, and, after the patch, their mail subscriptions. The exception is an allow-list of controller names and actions. It is not a general “you may edit anyone you can name.”

`UserAware` is the shared `before_action` for the token and SSH key controllers. On the vulnerable tree it looked like this:

```ruby
module Foreman::Controller::UserAware
  extend ActiveSupport::Concern
  include Foreman::Controller::UserSelfEditing

  included do
    before_action :find_user
  end

  def resource_scope(...)
    super.where(:user => @user)
  end

  def find_user
    if editing_self?
      @user = User.current
    else
      @user = User.find(params[:user_id])
    end
  end
end
```

`resource_scope` does call `super` before adding `where(user: @user)`. The parent authorization lives in that `super`. Create never calls `resource_scope`. It uses `@user` from `find_user` and builds the child directly.

The mail controller is not a `UserAware` controller. It repeated the same lookup in each action, with one extra mistake in `validate_params`. Grouping it with the concern is fair as a bug class. It is the wrong place to look if you are confirming the patch: the mail changes are in `mail_notifications_controller.rb`.

Red Hat’s published impact for the token and key bugs is limited to accounts visible in the caller’s organization and location scope, including administrator accounts inside that scope. `find_user` itself is a primary-key lookup. The taxonomy bound is the product-security conclusion about who those lookups can affect in Satellite, and it is the bound operators should use when they estimate exposure.

![PAT and SSH create skip the parent scope while list, show, and revoke enter it](https://cdn.hashnode.com/uploads/covers/641c1b0f429c76261884ee2d/20191100-b4f4-4da2-9793-45093e01d537.jpg align="center")

## CVE-2026-86322: a personal access token for somebody else

Personal access tokens are how Foreman authenticates API clients without a password. `PersonalAccessToken.generate_token` stores a hash and keeps the plaintext only in the `token_value` accessor. The create template renders that accessor. The response is the only time the secret exists. After that, `User.try_to_login` accepts the token on an API request through `authenticate_by_personal_access_token`.

The vulnerable create action was:

```ruby
def create
  @personal_access_token = PersonalAccessToken.new(
    personal_access_token_params.merge(:user => @user)
  )
  @token_value = @personal_access_token.generate_token
  process_response @personal_access_token.save
end
```

`@user` is whatever `find_user` loaded. `show` and `destroy` are wrapped in `before_action :find_resource, only: %w{show destroy}`. `index` uses `resource_scope_for_index`. Create is the action that mints a credential, and it is the action that skipped the parent scope.

The model looks, at first glance, like a backstop:

```ruby
def check_permissions_after_save
  return true if user == User.current
  super
end
```

The early return is the self-service case: a user creating their own token does not need a second check. Every other owner falls through to `Authorizable`, which tests `create_personal_access_tokens` against the token. The attacker’s role already grants that verb, usually without a search filter that mentions the victim. The callback succeeds. The plaintext goes back in the JSON.

Foreman already has a special case for the operation this bug imitates. `User#ensure_admin_password_changed_by_admin` refuses a non-admin attempt to change an administrator’s password. Token create had no equivalent. A Manager or Organization admin who cannot edit the administrator, and who cannot change that administrator’s password, could still mint a non-expiring token for an administrator visible in their taxonomy and then call the API as that administrator.

The practical consequence is account takeover of the target, with the confidentiality, integrity, and availability of that account. When the target is an administrator, Red Hat rates the outcome as compromise of the Satellite deployment. The attack needs a real account that already holds token-creation rights, and it needs a target id the caller can resolve inside their taxonomy. Those two constraints are why the vector is `PR:L` and why the severity is Important rather than Critical.

There is no Red Hat mitigation that meets the product-security bar for ease of use, coverage, and stability. The fix is the erratum.

## CVE-2026-86324: an SSH public key on somebody else’s account

`Api::V2::SshKeysController#create` was the same shape, on the same concern:

```ruby
def create
  @ssh_key = SshKey.new(ssh_key_params.merge(:user => @user))
  process_response @ssh_key.save
end
```

A caller with `create_ssh_keys` chooses the parent by `user_id` and supplies their own public key. The key is stored on the victim. Red Hat’s short description stops at that write and at features that export the user’s keys. The longer product description also follows the key into provisioning: Foreman templates that include the user’s SSH keys will place the injected key on hosts that user builds.

The published score is integrity-only, 4.3, Moderate. That scores the API effect, a low-integrity write of a key onto a user row. Host access is a later consequence, and it happens only if something exports that user’s keys onto a machine. The original report estimated 5.3 with that host path in mind. The assigned vector is the one in the CVE record.

Red Hat dates the vulnerable create path to Foreman 1.15.0, when per-user SSH keys were added. The upstream fix covers the API create action and the UI `SshKeysController#create`, which built the key from the same `@user`.

This is a different bug from disclosure of compute-resource key pairs. Here the attacker adds a key. They do not read a key Foreman already held for a compute resource.

## CVE-2026-86323: mail subscriptions, and a 403 that did not stop the write

Per-user mail notification API actions arrived in Foreman 2.2.0. The controller never included `UserAware`. On `be21b67` the list action was:

```ruby
def user_mail_notifications
  @user = User.find(params[:id])
  @user_mail_notifications = @user.user_mail_notifications.map do |user_mail_notification|
    mail_notification = @user.mail_notifications.find { |mail_notification|
      mail_notification.id == user_mail_notification.mail_notification_id
    }
    user_mail_notification.attributes.merge(
      'name' => mail_notification.name,
      'description' => mail_notification.description
    )
  end
  render :json => @user_mail_notifications.as_json
end
```

The route is a member route, `GET /api/v2/users/:id/mail_notifications`, so the user id arrives as `params[:id]`. The apipie declaration on the same method says `:user_id`. The action reads `:id`. Either way, the lookup is an unscoped `User.find`, and the permission on the action is `view_mail_notifications`.

The JSON includes the subscription, the interval, and `mail_query`. `mail_query` is the scoped-search string stored for summary notifications, typically an audit filter. It is a description of what that person chose to watch. A Viewer in the same install can read it for any user id the lookup returns.

Create and update had a check, and the check did not control the action:

```ruby
def create
  @user = User.find(params[:user_id])
  validate_params params[:mail_notification_id]
  # ... build a UserMailNotification ...
  @user.user_mail_notifications << user_mail_notification
end

def validate_params(mail_notification_id)
  # ...
  deny_access N_("You do not have permission to add a mail notification to another user") \
    unless @user == User.current || User.current.admin?
  # further validation, then return to create
end
```

`deny_access` renders the forbidden response and returns false. It does not throw, and it does not halt the filter chain of the caller, because it is an ordinary method call in the middle of `validate_params`. The return value is discarded. `create` continues, appends the subscription, and the row is committed. The HTTP status is then either the 403 already rendered or a 500 from rendering a second time. The database change is not rolled back by the error response.

Destroy did not have this hole. It deleted only inside `if @user == User.current || User.current.admin?` and called `deny_access` in the other branch. The same file contained a correct control-flow pattern and an incorrect one.

Reaching create still requires `edit_user_mail_notifications`, which is a management permission, not a Viewer permission. The read is the bug a default Viewer can hit. The write is the bug a user who is allowed to edit mail notifications can hit against an account they are not allowed to edit. The published CVSS vector matches the read: confidentiality low, no integrity, no availability. The write is real, it is in Red Hat’s extended description, and it did not get a separate score.

![Mail list is an unscoped find. Create renders 403 and then saves.](https://cdn.hashnode.com/uploads/covers/641c1b0f429c76261884ee2d/ad57e94a-d94d-4fea-8116-f78813e7af9f.jpg align="center")

## What the patch changes

The fixes do not try to make `deny_access` halt, and they do not rely on the model callback to infer a parent permission. They resolve the target user through an authorized scope before the action reads or writes, and they return immediately when that lookup fails.

`Foreman::Controller::AuthorizedUser#find_authorized_user`, extracted in the mail work and used by the token and key controllers, is:

```ruby
def find_authorized_user(permission, user_id = nil)
  if editing_self? && (user_id.nil? || user_id.to_s == User.current.id.to_s)
    return @user = User.current
  end

  user_id ||= params[:user_id]
  @user = User.authorized(permission).except_hidden.find_by(:id => user_id)
end
```

Token create and both SSH create actions now begin with:

```ruby
return not_found unless find_authorized_user(:edit_users)
```

Mail list, create, update, and destroy begin with the same helper, passing `params[:id]` or `params[:user_id]` so the member route and the nested routes both feed the lookup. `validate_params` no longer calls `deny_access`. The cross-user delete `if/else` is gone, replaced by the same early return.

`User#editing_self?` grew an entry for `api/v2/mail_notifications` covering `user_mail_notifications`, `create`, `update`, and `destroy` when the id is the caller’s. A user can still manage their own tokens, keys, and subscriptions without holding `edit_users` on the user table. The upstream tests lock that in, and they lock the opposite case: `create_personal_access_tokens` without `edit_users` does not create a token for anyone else; `edit_users` limited by a search filter such as `id = <allowed>` does not create a token, a key, or a subscription for an id outside the filter; a hidden user is not a target; the mail response does not contain another user’s `mail_query`.

Both layers remain. A cross-user token still requires `create_personal_access_tokens` and `edit_users` on that user. A cross-user key still requires `create_ssh_keys` and `edit_users`. Listing another user’s mail subscriptions requires `view_mail_notifications` and `edit_users`. `edit_users` alone, without the child permission, is forbidden. That is the arrangement the nested-resource design had for index and revoke, applied at last to create.

`find_user` on the concern still performs `User.find` for actions that have not opted into the helper. The security boundary for these three CVEs is the explicit check at the start of the actions that mint credentials, attach keys, or touch subscriptions. Reviewing a later nested controller means checking that its create action calls `find_authorized_user` (or `resource_scope`) rather than assuming the `before_action` did the work.

![Each fixed action looks the user up with edit_users before it touches data](https://cdn.hashnode.com/uploads/covers/641c1b0f429c76261884ee2d/98dd9e6e-a52e-46b3-8e25-a37e5237cc78.jpg align="center")

Upstream commits, all by Adam Ruzicka:

| CVE | Commit | What it changes |
| --- | --- | --- |
| CVE-2026-86322 | [`0a48e0b68bb9d079bcbb0b45f93a186686064d97`](https://github.com/theforeman/foreman/commit/0a48e0b68bb9d079bcbb0b45f93a186686064d97) | `return not_found unless find_authorized_user(:edit_users)` in token create. Authored 21 October 2026. Cherry-picked from `d59207e82840eb162dcd9e5f27451611b5564839`. Redmine [#40032](https://projects.theforeman.org/issues/40032). |
| CVE-2026-86324 | [`22e06ae1bf83741e93e7b12a0ff2eaf7cefc000d`](https://github.com/theforeman/foreman/commit/22e06ae1bf83741e93e7b12a0ff2eaf7cefc000d) | The same gate on API and UI SSH key create. Authored 21 October 2026. Cherry-picked from `048acce715dc2ab2cc8657ec25a9c10cd9ceab68`. Redmine [#40034](https://projects.theforeman.org/issues/40034). |
| CVE-2026-86323 | [`698ff2eed23eabcd1fa8858c76b6f9add83dbd66`](https://github.com/theforeman/foreman/commit/698ff2eed23eabcd1fa8858c76b6f9add83dbd66) and [`0c30be0bd756e01b0a03f73d7ab21bff5062844a`](https://github.com/theforeman/foreman/commit/0c30be0bd756e01b0a03f73d7ab21bff5062844a) | The shared helper, the `editing_self?` mail cases, and the controller gates. `deny_access` removed from `validate_params`. Authored 26 October 2026. Redmine [#40033](https://projects.theforeman.org/issues/40033). |

The public `develop` history shows these commits on 16 November 2026. The Satellite builds that contain the fix were published on 12 and 13 November 2026.

## After you patch

Install the erratum for the Satellite version you run. Red Hat does not publish a configuration workaround for these three.

The upgrade stops new cross-user creates. It does not revoke tokens or keys that already exist. On each Foreman or Satellite that ran a vulnerable build, review:

- Personal access tokens owned by users who did not create them, and tokens owned by administrator accounts that a non-admin role would not normally manage. `PersonalAccessToken` is audited, with the token hash and `last_used_at` excluded. Revoke tokens that the account owner does not recognize. A token with no expiry remains valid until it is revoked.
- SSH public keys on user accounts, especially keys added to administrators or to users who provision hosts. Remove keys the account owner did not upload before the next build that exports user keys.
- User mail subscriptions and `mail_query` values that changed without the user doing it. The write bug could leave a row behind a 403 in the logs, so a forbidden response in the access log is not evidence that the update failed.

Treat the `mail_query` values themselves as sensitive in that review. They were readable by Viewer for the whole life of the vulnerable list action, which Red Hat dates to Foreman 2.2.0.

## Why the type keeps coming back

The action permission and the parent permission answer different questions, and only one of them is attached to the route. `create_personal_access_tokens` sounds like it is about a specific token. In the seeded roles it is a verb the caller holds for the resource class. The id in the URL is a second authorization decision, and it has to be written down in the action that consumes the id.

`check_permissions_after_save` cannot substitute for that decision when its permission name is derived from the child class. A callback that asks “may you create a token?” will say yes to the person who was just allowed to call the create action.

`deny_access` is a renderer. It becomes control flow only if the caller returns on it. An expression whose result is thrown away will render the error and then do the work the error was meant to refuse. The mail destroy action showed the durable form: put the side effect in the authorized branch.

`editing_self?` is an allow-list. Adding a nested API means adding that controller and its actions to the allow-list if self-service should keep working, and adding a test where the id is someone else. The mail list action had neither, which is how a Viewer permission became a cross-user read.

## Timeline

| Date | Event |
| --- | --- |
| 2 September 2026 | Vulnerable behavior confirmed on upstream `develop` at `be21b67`. |
| 7 September 2026 | Bugzilla [2529289](https://bugzilla.redhat.com/show_bug.cgi?id=2529289), [2529290](https://bugzilla.redhat.com/show_bug.cgi?id=2529290), and [2529291](https://bugzilla.redhat.com/show_bug.cgi?id=2529291) opened. |
| 21 October 2026 | Token and SSH key fixes authored. |
| 26 October 2026 | Mail notification fix authored. |
| 12 November 2026 | CVE publication. RHSA-2026:99949, RHSA-2026:99950, RHSA-2026:99952. |
| 13 November 2026 | RHSA-2026:100120 for Satellite 6.19. |
| 16 November 2026 | Fixes visible on `theforeman/foreman` `develop`. |
| 26 November 2026 | [cve.org](http://cve.org) records updated. |

## References

- [CVE-2026-86322](https://www.cve.org/CVERecord?id=CVE-2026-86322) on [cve.org](http://cve.org), and the [Red Hat CVE page](https://access.redhat.com/security/cve/CVE-2026-86322)
- [CVE-2026-86323](https://www.cve.org/CVERecord?id=CVE-2026-86323) on [cve.org](http://cve.org), and the [Red Hat CVE page](https://access.redhat.com/security/cve/CVE-2026-86323)
- [CVE-2026-86324](https://www.cve.org/CVERecord?id=CVE-2026-86324) on [cve.org](http://cve.org), and the [Red Hat CVE page](https://access.redhat.com/security/cve/CVE-2026-86324)
- [RHSA-2026:99949](https://access.redhat.com/errata/RHSA-2026:99949), [RHSA-2026:99950](https://access.redhat.com/errata/RHSA-2026:99950), [RHSA-2026:99952](https://access.redhat.com/errata/RHSA-2026:99952), [RHSA-2026:100120](https://access.redhat.com/errata/RHSA-2026:100120)
- Upstream: [token create](https://github.com/theforeman/foreman/commit/0a48e0b68bb9d079bcbb0b45f93a186686064d97), [SSH key create](https://github.com/theforeman/foreman/commit/22e06ae1bf83741e93e7b12a0ff2eaf7cefc000d), [authorized-user helper](https://github.com/theforeman/foreman/commit/698ff2eed23eabcd1fa8858c76b6f9add83dbd66), [mail controller](https://github.com/theforeman/foreman/commit/0c30be0bd756e01b0a03f73d7ab21bff5062844a)