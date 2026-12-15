# Changelog

## 0.6.5

- Accepts EmDash 1.8.0: the peer ranges of `emdash` and `@emdash-cms/auth` are now `>=1.1.0 <1.9.0`. No code change in `src` beyond `VERSION`. Every symbol this package imports from `@emdash-cms/auth` (`createKyselyAdapter` from `adapters/kysely`, `completeInvite`, `validateInvite`, `generateTokenWithHash`) and from `emdash` and `emdash/api/route-utils` still type-checks against the published 1.8.0 packages. The 1.8.0 changes near sign-in do not touch this package: the session cookie becomes `__Host-astro-session` in production builds, but the routes use Astro's `session` API (`regenerate`, `set`, `get`) and never read the cookie by name; the declared hook contract (#5364) does not apply because the plugin registers no hooks; magic-link and OAuth sign-ins now mark the address verified, which this package does not read; and development endpoints now exist only under `astro dev`, which is where the end-to-end test already runs.
- Unit tests (32) and the type check pass against `emdash` and `@emdash-cms/auth` 1.8.0 and `@cloudflare/kumo` 2.19.0 (the version admin 1.8.0 depends on, unchanged from 1.7.0). The end-to-end flows ran on a fresh 1.8.0 site (blog-cloudflare template, packed tarball, with emdash-admin-theme-classic 0.3.9 on) in Chromium and WebKit, and every flow passes (10 of 10 in each). End-to-end runner: the wait for EmDash's welcome dialog is 15 s instead of 5, because on a dev server still compiling 1.8.0 opened it after the 5 s window and it covered the "Not now" button in F8 (Chromium).

## 0.6.4

- Accepts EmDash 1.7.0: the peer ranges of `emdash` and `@emdash-cms/auth` are now `>=1.1.0 <1.8.0`. No code change in `src` beyond `VERSION`. Every symbol this package imports from `@emdash-cms/auth` (`createKyselyAdapter`, `completeInvite`, `validateInvite`, `generateTokenWithHash`) and from `emdash` and `emdash/api/route-utils` (`definePlugin`, `apiError`, `apiSuccess`, `getAuthProviderStorage`, `OptionsRepository`) is still exported with the same signature in the published 1.7.0 packages (compared against 1.6.0; the only export additions are `emdash/internal/editorial` and three setup helpers in `route-utils`). The core changes around sign-in in 1.7.0 (the magic-link and sign-up request routes answering before the email is sent, the development-only endpoints and console email provider applying only under `astro dev`, the first-admin setup fix for OAuth sign-in) do not touch the routes or the `me` contract this package uses.
- Unit tests (32) and the type check pass against `emdash` and `@emdash-cms/auth` 1.7.0 and `@cloudflare/kumo` 2.19.0 (the version admin 1.7.0 depends on, unchanged from 1.6.0). The end-to-end flows ran on a fresh 1.7.0 site in Chromium and WebKit and every flow passes (10 of 10 in each), forgot-password included (it answers 200 and the confirmation text; actual delivery needs an email provider).

## 0.6.3

- Accepts EmDash 1.6.0: the peer ranges of `emdash` and `@emdash-cms/auth` are now `>=1.1.0 <1.7.0`. No code change in `src` beyond `VERSION`. Every symbol this package imports from `@emdash-cms/auth` (`createKyselyAdapter`, `completeInvite`, `validateInvite`, `generateTokenWithHash`) and from `emdash/api/route-utils` is still exported, and the core changes around sign-in in 1.6.0 (recording the sign-in time after an email link or OAuth sign-in, the role fix for external-auth users) do not touch the routes or the `me` contract this package uses.
- Unit tests (32) and the type check pass against `emdash` and `@emdash-cms/auth` 1.6.0 and `@cloudflare/kumo` 2.19.0 (the exact version admin 1.6.0 depends on; 1.5.0 had 2.15.0). The end-to-end flows ran on a fresh 1.6.0 site with Kumo 2.19.0 in Chromium and WebKit and every flow passes, forgot-password included (it answers 200 and the confirmation text; actual delivery needs an email provider).

## 0.6.2

- Accepts EmDash 1.5.0: the peer ranges of `emdash` and `@emdash-cms/auth` are now `>=1.1.0 <1.6.0`. No code change in `src` beyond `VERSION`. `@emdash-cms/auth` 1.5.0 is byte-for-byte the 1.4.0 package apart from the version, and the core changes around sign-in (trailing slashes on public routes, invite creation no longer public, 503 instead of 401 when an external-auth user lookup fails, `POST /auth/me` gaining `setAdminLayout`) do not touch the routes or the `me` contract this package uses. Admin 1.5.0 still reads `loginHelp` from the provider's admin entry and still ships "Continue with {0}." untranslated in pt-BR, so the export stays.
- EmDash 1.5.0 answers 409 `SETUP_REQUIRED` from the dev bypass until the setup wizard is done; the end-to-end site must finish setup (the kit's `cms:bootstrap` does) before `dev@emdash.local` exists. End-to-end runner: the wait for the invite page is 30 s, as for the first load of the admin, because a cold dev server compiles it on first use.
- Unit tests (32) and the type check pass against `emdash` and `@emdash-cms/auth` 1.5.0 and `@cloudflare/kumo` 2.15.0 (the version admin 1.5.0 depends on; 1.4.0 had 2.6.0). The end-to-end flows ran on a fresh 1.5.0 site with Kumo 2.15.0 in Chromium and WebKit and every flow passes, forgot-password included (it answers 200 and the confirmation text; actual delivery needs an email provider).

## 0.6.1

- Accepts EmDash 1.4.0: the peer ranges of `emdash` and `@emdash-cms/auth` are now `>=1.1.0 <1.5.0`.
- The admin entry exports `loginHelp`, the line EmDash 1.3.1 and later show under the password form. Without it the core printed "Continue with {label}.", which has no translation, so a Portuguese panel read "Continue with e-mail e senha."; it now reads "Digite seu e-mail e sua senha para entrar." (or the English line). Older EmDash versions ignore the export.
- End-to-end runner: flows F1 and F8 close EmDash's first-login welcome dialog before looking for the page title (on a fresh database the modal hides the page from the accessibility tree), and F8 opens "My access" with the full URL. F8 now runs green.
- Unit tests (32) and the type check pass against `emdash` and `@emdash-cms/auth` 1.4.0, and the end-to-end flows ran on a fresh 1.4.0 site in Chromium and WebKit: every flow passes but forgot-password, which needs an email provider (the test site had none, as on 1.3.0).

## 0.6.0

- Every sign-in, the first one with a temporary password included, lands on the dashboard (or the `redirect` the login page was given). The one-time redirect to "My access" (`?first=1`) is gone; the suggestion to replace a temporary password and the one-time passkey offer stay on "My access". A `welcomed` key stored by 0.5.x is ignored.
- `VERSION` in the plugin descriptor now matches the package version.
- Unit tests (32) and the type check pass; on a 1.3.0 dev site the first sign-in with a temporary password answers `{ success: true }` with no redirect and writes no `welcomed`. The end-to-end flow F8 was updated but not run green this release: it stops earlier, at the administrator's email-link sign-in to Team access.

## 0.5.2

- Accepts EmDash 1.3.0: the peer ranges of `emdash` and `@emdash-cms/auth` are now `>=1.1.0 <1.4.0`. No code change. Unit tests (32) and the type check pass against `emdash` and `@emdash-cms/auth` 1.3.0, and the end-to-end flows ran on a 1.3.0 site in Chromium and WebKit: sign-in from the reset link, choosing a password, signing in with it, invite and first password, used link refused, removing the password, team access and the CSRF check all pass. The forgot-password flow needs an email provider and the test site had none; it answers the same `EMAIL_NOT_CONFIGURED` on 1.1.0 and 1.3.0 there, so run it on a site that sends email before relying on it. EmDash 1.3.0 ships the fix for the first-user passkey registration that opened no session on Cloudflare (emdash-cms/emdash#3998, PR #4000); that screen is the setup wizard and does not touch this package.

## 0.5.1

- Accepts EmDash 1.2.0: the peer ranges of `emdash` and `@emdash-cms/auth` are now `>=1.1.0 <1.3.0`. No code change. Unit tests (32) and the type check pass against `emdash` and `@emdash-cms/auth` 1.2.0. The end-to-end flows were last run on 1.1.0; run them on a 1.2.0 site before relying on a flow that sends email. The 1.2.0 issue where the first-user passkey registration does not open a session (emdash-cms/emdash#3998, fixed in #4000) is in the setup wizard and does not touch this package.

## 0.5.0

First public release. The package was built privately as `emdash-auth-password` (0.1.0 to 0.4.1, never published to npm) and is now **EmDash Admin Login Classic**, `emdash-admin-login-classic`.

- Renamed, and every identifier in a namespace shared with other packages now derives from the slug `admin-login-classic` (the npm name without `emdash-`): provider and plugin id (were `password` and `auth-password`), API routes under `/_emdash/api/auth/admin-login-classic/` (the admin route is `/_emdash/api/auth/admin-login-classic/admin`), storage `auth:admin-login-classic`, Worker secret `EMDASH_ADMIN_LOGIN_CLASSIC_SECRET` (was `EMDASH_AUTH_PASSWORD_SECRET`) and the rate-limit keys. Site rules keyed by the plugin id or by `/plugins/auth-password/` must change.
- Rate-limit keys now hold a hash of the client IP, as the README says. Before, the address sat in clear in the shared table and in its backups.
- Upgrading a site that ran the private 0.4.x, in this order: (1) set `EMDASH_ADMIN_LOGIN_CLASSIC_SECRET` to the SAME value as the old secret, because it is the key of every stored hash and a fresh value makes every password fail; (2) before the first request on 0.5.0 run `UPDATE OR IGNORE _plugin_storage SET plugin_id = 'auth:admin-login-classic' WHERE plugin_id = 'auth:password'; DELETE FROM _plugin_storage WHERE plugin_id = 'auth:password';` (run it again after restoring an older backup); (3) reset links emailed before the upgrade open the old page path, so the person should use My access.
- One file per language in `src/locales` (English, Brazilian Portuguese) behind a single registry. `Accept-Language` and `<html lang>` match by exact tag, then by base language. A test fails when a translation misses a key or drops a placeholder.
- Temporary passwords are drawn from the language's own word list (English words for `en`).
- Menu labels and the provider label come from the locale files instead of a hard-coded `pt-BR` check.
- The Team access page moved from `/acessos` to `/team`, and the first-sign-in redirect uses `?first=1` instead of `?primeiro=1`. A site that hides the page by path must update the rule.
- Source comments cut to the ones that explain a decision. The end-to-end test is in English and reads its texts from the locale files.
- CONTRIBUTING, SECURITY, CODE_OF_CONDUCT, issue and pull request templates. The publish workflow runs the tests first and publishes when the version changes on main.

## 0.4.1

- A temporary password lands on "My access" only on the first sign-in with it. Later sign-ins go to the home screen; the suggestion to replace it waits on "My access". A new temporary password from "Team access" starts over.
- The login button carries `data-auth-provider="password"`, the hook `emdash-admin-theme-classic` 0.3+ uses to put the password first on the sign-in card.

## 0.4.0

- "Team access" page ("Acessos"), administrators only: create someone's access with a generated temporary password (four words and a number) or give an existing person a new one, then copy a ready message with the address, email and password. The password is shown once.
- First sign-in with a temporary password opens "My access" with a suggestion to replace it (not mandatory) and a one-time passkey offer: "Turn on for this device" goes to EmDash's Security page, "Not now" hides it for good.
- Private route `POST/GET /_emdash/api/auth/password/admin`, moved to `/_emdash/api/auth/admin-login-classic/admin` in 0.5.0 (session or API token with the `admin` scope), so a script can create the access when a site is delivered.

## 0.3.2

- Sign-in button back to the outline style (the ghost style of 0.3.1 read as plain text).

## 0.3.1

- pt-BR button text in EmDash's own voice: "Entre com e-mail e senha" (next to "Entre com chave de acesso" and "Entre com link de e-mail") and "Voltar ao acesso".

## 0.3.0

- The plugin page is now "My access" ("Meu acesso"): a Password section and a Passkey section.
- Passkey section: explains what a passkey is, shows how many the person has (EmDash's own list route) and links to EmDash's Security page to create or manage them. Passkeys are never created or removed by this package.
- "Remove my password", for people who want to sign in only with a passkey. Offered and accepted only with at least one passkey (checked on the server), with an email notice.

## 0.2.0

- Removed the reset and invite pages the package served itself. They looked foreign next to the admin, and in production the reset form failed: the page sent `Referrer-Policy: no-referrer`, so browsers posted `Origin: null` and EmDash answered `CSRF_REJECTED`.
- Forgot password now emails a link to EmDash's own email-link confirmation screen (token in EmDash's `auth_tokens`, type `recovery`), which signs the person in and opens "My password".
- New native plugin `passwordPlugin()`: a "My password" page inside the admin, built with the admin's own components, backed by a private route (session and `X-EmDash-Request` required, API tokens refused).
- Invites: the button on EmDash's invite page accepts the invite and opens "My password".
- Sign-in limits per account and IP, plus a higher per-account ceiling, so a stranger cannot lock the owner out.
- "My password" shows the account email in a read-only `autocomplete="username"` field, so password managers save the new password under the right account.
- Arriving from the reset email, the page says the link signed the person in and what to do next.
- Email notice when a password is set or changed. Reset links use only the site's configured URL, never the request host.
- Proven end to end in Chromium and WebKit, and every flow passes (10 of 10 in each). End-to-end runner: the wait for EmDash's welcome dialog is 15 s instead of 5, because on a dev server still compiling 1.8.0 opened it after the 5 s window and it covered the "Not now" button in F8 (Chromium).

## 0.1.0

- First version.
