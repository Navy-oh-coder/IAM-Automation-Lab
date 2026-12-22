<!-- Copy of the original lab document, maintained in the Grafana-specific OIDC folder. -->

# Lab 2: OpenID Connect (OIDC) Federation & Security Fault Injection

## Overview

This lab integrates Grafana OSS with Microsoft Entra ID using OpenID Connect (OIDC) and the OAuth 2.0 Authorization Code Flow. The objective is to replace Grafana's standalone authentication with Entra ID sign-in and explore how federation configuration failures are detected.

**Application:** Grafana OSS  
**Identity provider:** Microsoft Entra ID  
**Deployment:** Docker  
**Local redirect URI:** `http://localhost:3000/login/generic_oauth`

> **Credential hygiene:** No tenant IDs, client IDs, client secrets, access tokens or other credentials are stored in this document. Use placeholders and inject secrets securely. The client secret used during the original exercise was exposed in working notes and must be revoked and replaced before the configuration is reused.

## 1. Architecture

- Grafana acts as the OIDC relying party (client).
- Microsoft Entra ID acts as the OpenID Provider (IdP).
- The browser handles the front-channel redirects between Grafana and Entra ID.
- Grafana's backend exchanges the authorisation code at the token endpoint.
- Grafana validates the returned identity information and establishes an application session.
- Group-based role mapping can assign Grafana roles when the required group claim is correctly issued and mapped.

## 2. Entra ID app registration

Create an app registration for Grafana.

| Setting | Value |
|---|---|
| Name | `IAM-Lab-OIDC-Grafana` |
| Platform | Web |
| Redirect URI | `http://localhost:3000/login/generic_oauth` |
| Delegated permission | `User.Read` |
| Additional permission used in the lab | `GroupMember.Read.All` |

Grant admin consent where required by the tenant's consent policy.

Record the following values securely for local configuration:

- Application (client) ID
- Directory (tenant) ID
- Client secret (store securely; never commit it)

## 3. Grafana Docker configuration

The following is a sanitised CMD example. Replace the placeholders locally and do not commit populated values.

```cmd
docker run -d -p 3000:3000 --name=grafana ^
  -e GF_AUTH_GENERIC_OAUTH_ENABLED=true ^
  -e GF_AUTH_GENERIC_OAUTH_NAME="Entra ID" ^
  -e GF_AUTH_GENERIC_OAUTH_ALLOW_SIGN_UP=true ^
  -e GF_AUTH_GENERIC_OAUTH_CLIENT_ID="<CLIENT_ID>" ^
  -e GF_AUTH_GENERIC_OAUTH_CLIENT_SECRET="<CLIENT_SECRET>" ^
  -e GF_AUTH_GENERIC_OAUTH_SCOPES="openid profile email offline_access User.Read" ^
  -e GF_AUTH_GENERIC_OAUTH_AUTH_URL="https://login.microsoftonline.com/<TENANT_ID>/oauth2/v2.0/authorize" ^
  -e GF_AUTH_GENERIC_OAUTH_TOKEN_URL="https://login.microsoftonline.com/<TENANT_ID>/oauth2/v2.0/token" ^
  -e GF_AUTH_GENERIC_OAUTH_API_URL="https://graph.microsoft.com/v1.0/me" ^
  -e GF_AUTH_GENERIC_OAUTH_LOGIN_ATTRIBUTE_PATH="preferred_username" ^
  -e GF_AUTH_GENERIC_OAUTH_ID_TOKEN_ATTRIBUTE_NAME="id_token" ^
  grafana/grafana
```

The original exercise also tested a group-based role expression using a group object ID. That mapping is intentionally not included as a working default here: it depends on the group claim being present in the token (or on a separate, correctly implemented Graph membership lookup). The `/v1.0/me` endpoint returns the signed-in user's profile; it does not itself return group memberships. Configure and verify the group claim source and Grafana role mapping before relying on automatic Admin/Viewer assignment.

## 4. OIDC authorisation-code flow

1. The user selects **Sign in with Entra ID** in Grafana.
2. Grafana redirects the browser to the Entra ID authorisation endpoint with the client ID, redirect URI, scopes and protocol parameters.
3. The user authenticates with Entra ID and completes any required MFA or consent steps.
4. Entra ID redirects the browser to Grafana's callback URI with a short-lived authorisation code.
5. Grafana's backend sends the code to the token endpoint and authenticates as the registered client.
6. Entra ID returns tokens, including an ID token and (where requested) an access token.
7. Grafana validates the identity response, resolves user attributes and applies configured role mapping before creating the application session.

The ID token communicates authentication and identity claims to the client. The access token is intended for the resource/API identified by its audience; it is not interchangeable with the ID token.

## 5. Fault injection and troubleshooting

| Test | Change | Observed result | Security relevance |
|---|---|---|---|
| Client ID mismatch | Replaced the configured client ID with an invalid value and restarted Grafana. | `AADSTS700016`: application identifier was not found in the directory. | Demonstrates that Entra ID only accepts requests for recognised application registrations in the specified tenant. |
| Redirect URI mismatch | Changed the registered redirect URI so it no longer matched Grafana's callback URI. | `AADSTS50011`: redirect URI mismatch. | Enforces exact callback URI registration and helps prevent authorisation responses being sent to an unintended endpoint. |

## 6. Security observations and follow-up validation

- **Protect client credentials:** use a secret store or securely injected environment variables. Avoid command history, screenshots and repository commits containing secrets.
- **Use HTTPS outside local development:** localhost HTTP is a development exception. Production redirect URIs should use HTTPS.
- **Validate tokens:** check signature, issuer (`iss`), audience (`aud`), expiry (`exp`) and relevant protocol protections such as `state` and `nonce`.
- **Verify group claims:** inspect a redacted token payload and confirm the expected group object ID is actually present before enabling role mapping.
- **Apply least privilege:** do not grant Graph permissions unless the chosen implementation requires them. If Graph is used for membership lookup, implement the appropriate endpoint and permissions rather than assuming `/me` contains group membership.
- **Review role assignment:** test both a user in the privileged group and a user outside it. Confirm the resulting Grafana role and the behaviour when group claims are missing or overage is indicated.

## 7. Skills practised

- Microsoft Entra ID app registrations and OAuth/OIDC configuration
- OIDC Authorization Code Flow
- Client authentication and token exchange
- Docker-based application configuration
- Federation troubleshooting using Entra ID error codes
- Identity claims and application RBAC concepts
- Security validation and credential-handling hygiene

## 8. Lab outcome

Successfully configured and tested a local Grafana-to-Entra ID OIDC sign-in integration, then deliberately introduced client registration and redirect URI faults to observe the resulting Entra ID errors.

**Next suggested exercise:** SAML 2.0 federation, followed by SCIM 2.0 provisioning to build out authentication, provisioning and authorisation coverage.
