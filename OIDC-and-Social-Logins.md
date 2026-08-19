# Authentication

By default, Gaseous Server uses password-based authentication. From version 2.0 onward you can enable stronger options: Two-Factor Authentication (2FA) and OAuth2 / OIDC based sign‑in.

## Two-Factor Authentication (2FA)

Recommended when using password (non-OIDC) authentication on an internet-facing server.

Steps:
1. Click your avatar (top right).
2. Choose Profile and Account.
3. Open Two Factor Authentication.
4. Click Enable 2FA.
5. Scan the displayed QR code with an authenticator app.
6. Enter the generated code and click Confirm.
7. Close the dialog.

## OAuth2 / OIDC Sign-In

Supported providers:
- Google
- Microsoft
- Custom OIDC (authority + client credentials)

You may enable any combination. A user record is created automatically on first successful login. If multiple providers return the same verified email, the user can sign in with any of them.

Note: Provider-specific setup (e.g. creating client IDs/secrets) is not covered here.

### OIDC callback URL

Register this callback URL with the OIDC provider:

```text
https://<gaseous-server-host>/signin-oidc
```

Use the externally visible HTTPS scheme and host. If Gaseous Server is behind a reverse proxy, register the public URL, not the internal container URL.

### Managing roles and age restrictions from OIDC

Gaseous Server reads these optional claims from the OIDC ID token or UserInfo response on every OIDC login. The role claim can use the standard OIDC names shown below, so this works with Authentik, PocketID, Microsoft Entra ID, Keycloak, and other compatible providers:

| Claim | Values | Effect |
| ----- | ------ | ------ |
| `role`, `roles`, `groups`, `gaseous_role` | `Player`, `Gamer`, or `Admin` | Synchronizes the local Gaseous role. Keycloak `realm_access.roles` and `resource_access.*.roles` are also supported. If omitted, a user with no local role receives `Player`. |
| `gaseous_age_restriction` | `Child`, `Teen`, `Mature`, or `Adult` (or `1`-`4`) | Sets the user's maximum allowed game age group. |
| `gaseous_include_unrated` | `true` or `false` | Controls whether unrated games are included. |

When a recognized role claim is present, the three built-in roles are synchronized on each OIDC login, so the provider claim can remove a previous local role. Only issue `Admin` to trusted users. Claims with other values are ignored.

OIDC does not define a standard age-restriction claim. To manage age restrictions, configure the provider to emit `gaseous_age_restriction` and, optionally, `gaseous_include_unrated` in the ID token or UserInfo response. These names are provider-neutral and can be added through claims, scopes, or property mappings supported by the selected provider.

Configure these settings under the SocialAuthConfiguration section (or via environment variables):

| Config Setting            | Env Var                | Description / Value |
| ------------------------- | ---------------------- | ------------------- |
| PasswordLoginEnabled      | passwordloginenabled   | Enable/disable password login (true/false). |
| GoogleClientId            | googleclientid         | Google OAuth2 client ID. |
| GoogleClientSecret        | googleclientsecret     | Google OAuth2 client secret. |
| MicrosoftClientId         | microsoftclientid      | Microsoft application (client) ID. |
| MicrosoftClientSecret     | microsoftclientsecret  | Microsoft client secret. |
| OIDCAuthority             | oidcauthority          | Base authority URL (e.g. https://id.example.com). |
| OIDCClientId              | oidcclientid           | OIDC client ID. |
| OIDCClientSecret          | oidcclientsecret       | OIDC client secret. |

Important: Any enabled OAuth2 / OIDC provider will create a local account on successful authorization. Restrict provider access (e.g. allowed domains, tenant restrictions) to prevent unwanted account creation.
