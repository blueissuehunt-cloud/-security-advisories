# strapi-plugin-email-designer-5: Missing authorization on admin routes allows low-privileged admins to change password reset emails

- **Package:** `strapi-plugin-email-designer-5` (npm), vendor `BayBreezy`
- **Repository:** https://github.com/BayBreezy/strapi-plugin-email-designer-5
- **Weakness:** CWE-862 Missing Authorization
- **Affected versions:** 0.0.10 through 0.1.0
- **Fixed versions:** none known at the time of writing
- **CVSS 4.0:** 8.4 (High) `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:L/VI:H/VA:N/SC:H/SI:H/SA:N`
- **CVE:** requested from MITRE CNA-LR (ID will be added here once assigned)

## Summary

The plugin registers 17 admin API routes, all with `config: { policies: [] }`. None of them uses `admin::hasPermissions`. The plugin registers the permission `plugin::email-designer-5.menu-link`, but only the admin menu uses it; the backend never checks it.

As a result, any authenticated Strapi administrator, including the built-in Author role with no plugin or settings permissions, can call every plugin endpoint. This includes:

- `POST /email-designer-5/core/reset-password` and `POST /email-designer-5/core/user-address-confirmation`, which overwrite the users-permissions core email templates (password reset and email confirmation). Strapi's own endpoint for these templates requires `plugin::users-permissions.email-templates.update`; the plugin writes to the same store without that check.
- `POST /email-designer-5/email/test-send`, which sends an email with any content to any recipient through the site's configured email provider.
- Reading, creating, changing and deleting email templates and their version history, and reading the plugin configuration (`GET /email-designer-5/config`).

## Impact

A low-privileged administrator can change the password reset email sent to end users, for example so that the reset link points to a server they control while still including the reset token. Any end user who then requests a password reset sends their token to that server, which allows taking over the account. The same access allows sending phishing emails from the organization's email infrastructure and tampering with all email templates.

## Verification

Tested on Strapi 5.66.0 with strapi-plugin-email-designer-5 0.1.0, using an admin account with the built-in Author role:

1. Control: `GET /users-permissions/email-templates` returned 403 (Policy Failed).
2. `GET /email-designer-5/config` returned 200 with the plugin configuration.
3. `GET /email-designer-5/core/reset-password` returned 200 with the core reset-password template.
4. `POST /email-designer-5/core/reset-password` returned 200 `{"message":"Saved"}`.
5. `POST /email-designer-5/templates/new` returned 200 and created a template.
6. As Super Admin, `GET /users-permissions/email-templates` showed the reset-password subject and body overwritten with the values sent by the Author account.

## Preconditions

- The attacker has any Strapi admin account (for example Author or Editor).
- Account takeover of end users additionally requires a user to request a password reset after the template is changed.

## Mitigation

Until a fix is released:

- Only give admin accounts to trusted users, or disable the plugin.
- Check the users-permissions email templates (Settings > Users & Permissions > Email templates) for unexpected changes, especially links in the reset password email.

Suggested fix: add `admin::isAuthenticatedAdmin` and `admin::hasPermissions` (`plugin::email-designer-5.menu-link`) to every admin route, and also require `plugin::users-permissions.email-templates.read` / `.update` on the `/core/:coreEmailType` routes.

## Timeline

- 2026-12-17: Issue verified. Maintainer notified by email. CVE ID requested from MITRE CNA-LR. Public advisory.

## Credit

Dinh Thanh Nam
