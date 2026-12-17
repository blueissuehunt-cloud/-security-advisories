# strapi-plugin-oidc: Privilege escalation to Super Admin via OIDC default role

- **Package:** `strapi-plugin-oidc` (npm), vendor `edmogeor`
- **Repository:** https://github.com/edmogeor/strapi-plugin-oidc
- **Weakness:** CWE-269 Improper Privilege Management
- **Affected versions:** 1.0.0 through 2.0.4
- **Fixed versions:** none known at the time of writing
- **CVSS 4.0:** 7.5 (High) `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N`
- **CVE:** requested from MITRE CNA-LR (ID will be added here once assigned)

This is a different issue from CVE-2026-123977 (case-sensitive path check) in the same package.

## Summary

The plugin lets an administrator choose a default Strapi admin role that is given to users on their first OIDC login. The admin API that stores this setting, `PUT /strapi-plugin-oidc/oidc-roles`, only requires the plugin's own `plugin::strapi-plugin-oidc.update` permission and accepts any admin role ID, including the Super Admin role. It never checks whether the caller may assign that role.

An administrator whose role grants only that plugin permission can therefore:

1. set the OIDC default role to Super Admin,
2. add a second email address they control to the plugin whitelist (same permission), and
3. log in through OIDC with that second identity.

On that first login the plugin creates a new admin user with the Super Admin role.

## Details

- The route `PUT /oidc-roles` is protected only by `admin::hasPermissions` with `plugin::strapi-plugin-oidc.update`. There is no Super Admin check.
- The request body is validated only as an array of numbers (`z.coerce.number()`). Role IDs are not checked for existence or assignability.
- For a new OIDC user without group claims, the stored default roles are passed directly to Strapi's admin user service when the account is created.
- `POST /whitelist` is protected by the same single permission.

Strapi's own admin interface does not let a non-Super-Admin assign the Super Admin role. The plugin reaches the same result by calling the admin user service directly. A permission meant for configuring SSO should not be enough to create a Super Admin.

## Verification

Tested on Strapi 5.66.0 (Community) with strapi-plugin-oidc 2.0.4 and Keycloak 25.0.6:

1. Created a custom admin role whose only permission is `plugin::strapi-plugin-oidc.update`, and an admin user A with that role. A received 403 on `GET /admin/users` and `GET /admin/roles`.
2. As A: `PUT /strapi-plugin-oidc/oidc-roles` with role ID 1 (Super Admin) returned 204. `POST /strapi-plugin-oidc/whitelist` with a second email returned 200.
3. Logged in through OIDC as the second identity, which had never existed in Strapi before.
4. The new account was created with the Super Admin role. It received 200 on `GET /admin/users` and `GET /admin/roles`, and the plugin's own audit log recorded `user_created` with roles `Super Admin`.

## Preconditions

- A non-Super-Admin role has been granted `plugin::strapi-plugin-oidc.update` (for example to delegate SSO configuration).
- The attacker controls a second identity with a verified email at the configured identity provider.

## Mitigation

Until a fix is released:

- Treat `plugin::strapi-plugin-oidc.update` as equivalent to Super Admin and grant it only to Super Admins.
- Review the plugin's default role setting and whitelist, and check the admin user list for unexpected Super Admin accounts.

Suggested fix: validate submitted role IDs against the roles the caller may assign, reject the Super Admin role unless the caller is a Super Admin, and restrict `PUT /oidc-roles` and `POST /whitelist` to Super Admins.

## Timeline

- 2026-12-15: Issue verified. CVE ID requested from MITRE CNA-LR.
- 2026-12-17: Public advisory. The maintainer could not be reached for an earlier report on this package.

## Credit

Dinh Thanh Nam
