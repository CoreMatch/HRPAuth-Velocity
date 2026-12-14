# ADR-0003: Service Auth via OAuth2 client_credentials (Super Client)

- **Status**: accepted

## Context

The plugin must authenticate itself to HRPAuth to perform privileged
operations. It uses a proper OAuth2 flow so that service tokens are
short-lived and issued by the core rather than statically configured.

## Decision

The plugin obtains a service token via the **OAuth2 `client_credentials`
grant**, using HRPAuth's built-in super client:

- `OAuthClient` POSTs to `{url}/oauth/token` with form body
  `grant_type=client_credentials&client_id=...&client_secret=...`, caches the
  token (expiring it 30s early), and parses `access_token`/`expires_in`.
- The `client_id`/`client_secret` come from plugin config and correspond to
  HRPAuth's `oauth2.super_client_id`/`super_client_secret` (the built-in super
  client, which allows only `client_credentials`).
- The plugin does **not** call HRPAuth's `/services/*` inter-service endpoints.
  Its only outbound URLs are `/oauth/token`, `/yggdrasil-api/admin/claim-user`,
  and `/yggdrasil-api/admin/force-bind`; the `/yggdrasil-api` prefix is the
  core relay prefix, stripped and forwarded by the HRPAuth core (see entry
  [0002](0002-admin-endpoints-relayed-to-yggdrasil-api.md)).

## Consequences

- The token request sends **no scope parameter**, so the core applies its
  default scope handling. The current core resolver returns the scopes configured for the client when the request omits scope.
- Cost: the plugin depends on the super client secret being correctly
  configured; token acquisition failure blocks `reg`/`forcebind`.

## Evidence

- Token acquisition: `src/main/java/com/hrp/auth/proxy/OAuthClient.java:L40-L50 fp=b5f87ada ~ private String fetchToken() throws Exception {`
  (POST `/oauth/token`, form body `:41-43`), caching `:33-38`, parsing
  `:58-60`; URL at `:46`.
- Super client linkage: plugin config credentials
  `src/main/java/com/hrp/auth/proxy/config/Config.java:L172-L173 fp=72f442da ~ sb.append("# oauth2.super_client_id -> client-id` (comment
  pointing to core `oauth2.super_client_id/secret`); core super client
  uses `upsertBuiltInSuperClient` in the [Armorial Core OAuth2 service](https://github.com/CoreMatch/Armorial-Core/blob/main/services/oauth2_service.go).
  The [token controller](https://github.com/CoreMatch/Armorial-Core/blob/main/controllers/oauth2_controller.go)
  calls `ExchangeClientCredentials`. The [auth level resolver](https://github.com/CoreMatch/Armorial-Core/blob/main/controllers/auth_level.go)
  evaluates the resulting service token.
- No `/services/*` calls from the plugin: grep `URI.create` yields exactly
  `src/main/java/com/hrp/auth/proxy/OAuthClient.java:L46-L46 fp=565dfd28 ~ .uri(URI.create(hrpAuth.getUrl() + "/oauth/token`,
  `src/main/java/com/hrp/auth/proxy/RegisterCommand.java:L75-L75 fp=498932a4 ~ .uri(URI.create(config.getHrpAuth().getUrl() + "`,
  `src/main/java/com/hrp/auth/proxy/ForceBindCommand.java:L73-L73 fp=b4828da6 ~ .uri(URI.create(config.getHrpAuth().getUrl() + "`.
- Empty scope in the current core: `issueClientCredentialsToken` calls `resolveRequestedScopes`.
  The [resolver](https://github.com/CoreMatch/Armorial-Core/blob/main/services/oauth2_service.go)
  returns the client's configured scopes when the requested scope is blank.
