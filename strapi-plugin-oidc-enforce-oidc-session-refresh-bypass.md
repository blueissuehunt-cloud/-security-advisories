# strapi-plugin-oidc: Enforce OIDC does not stop local admin sessions from refreshing

- **Package:** `strapi-plugin-oidc` (npm), vendor `edmogeor`
- **Repository:** https://github.com/edmogeor/strapi-plugin-oidc
- **Weakness:** CWE-862 Missing Authorization
- **Affected versions:** 1.2.0 through 2.0.4 (confirmed on 2.0.4 with Strapi 5.66.0)
- **Fixed versions:** none known at the time of writing
- **CVSS 4.0:** 6.0 (Medium) `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N`
- **CVE:** requested from MITRE CNA-LR (ID will be added here once assigned)

This is a different issue from CVE-2026-123977 and from the default role privilege escalation in the same package.

## Summary

When the "Enforce OIDC" setting is enabled, the plugin is meant to end local (password-based) admin sessions by refusing token refresh for sessions not created through OIDC. The plugin returns "Session was not created via OIDC. Please log in again." for such requests.

The check is applied only to the path `/admin/token/refresh`. Strapi 5 does not have that route (it returns 405). Strapi 5 renews admin access tokens through `POST /admin/access-token`, which the plugin explicitly excludes from enforcement. A local admin session that existed before Enforce OIDC was turned on can therefore keep getting new access tokens and keep its admin access until the session expires under Strapi's session settings.

## Verification

Tested on Strapi 5.66.0 (Community) with strapi-plugin-oidc 2.0.4:

1. Logged in locally as an admin while Enforce OIDC was off, keeping the `strapi_admin_refresh` cookie.
2. Enabled Enforce OIDC. A new local login (`POST /admin/login`) returned 403 "Local login is disabled. Please use OIDC."
3. `POST /admin/token/refresh` with the local refresh cookie returned 401 from the plugin's guard. The same request with any extra cookie returned 405, showing the route does not exist in Strapi 5.
4. `POST /admin/access-token` with the same local refresh cookie and no OIDC cookie returned 200 with a new access token. Repeating it with the rotated cookie also returned 200.
5. `GET /admin/users/me` with the new token returned 200 for the Super Admin account.
6. Control: `POST /admin/access-token` with no cookie returned 401.

The Strapi admin client calls `/admin/access-token` when an access token expires, so the session keeps working in the browser without any special action.

## Preconditions

- Enforce OIDC is enabled.
- The attacker holds a local admin session created before enforcement was enabled (for example an account that the administrator intended to cut off by switching to OIDC).

## Mitigation

Until a fix is released:

- After enabling Enforce OIDC, revoke existing admin sessions (for example by rotating `ADMIN_JWT_SECRET` or the admin session secret and restarting), so all users must log in again through OIDC.
- Keep admin session lifespans short.

Suggested fix: apply the OIDC session check to `POST /admin/access-token` and remove it from the excluded paths. Base the check on a verified server-side session property rather than on the presence of a cookie.

## Timeline

- 2026-12-15: Issue verified. CVE ID requested from MITRE CNA-LR.
- 2026-12-17: Public advisory. The maintainer could not be reached for an earlier report on this package.

## Credit

Dinh Thanh Nam
