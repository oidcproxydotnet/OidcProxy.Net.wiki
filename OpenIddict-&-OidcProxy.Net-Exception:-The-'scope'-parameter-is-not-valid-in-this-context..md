After updating OidcProxy.Net to version 1.3.0, when using OpenIddict you might encounter this issue:

```
An unhandled exception occurred while processing the request.
ApplicationException: Unable to retrieve token. OIDC server responded BadRequest: {
"error": "invalid_request",
"error_description": "The 'scope' parameter is not valid in this context.",
"error_uri": "https://documentation.openiddict.com/errors/ID2074"
}
OidcProxy.Net.OpenIdConnect.OpenIdConnectIdentityProvider.GetTokenAsync(string redirectUri, string code, string codeVerifier, string traceIdentifier) in OpenIdConnectIdentityProvider.cs, line 90
```

## What's causing the issue?
Previous versions of the OidcProxy had a bug: in some cases, exchanging the code for a token was done incorrectly. If the `openid` scope and the `offline_access` scope were not set in the config, these scopes were not included in the token-request. Consequently, when requesting the token, not all identity providers returned an `id_token` nor a `refresh_token` causing the software to throw an exception upon renewal of the `access_token` to expire after an hour or so. 

To fix this, the `openid` scope and the `offline_access` are now always included in the token-request, however.. In some cases, with OpenIddict, this causes an issue: "The 'scope' parameter is not valid in this context."

The details can be found in this commit: 



Previous versions of OidcProxy had a bug: in some cases, the code exchange for a token was inaccurately executed. When the `openid` scope and the `offline_access` scope were not configured, these scopes were omitted from the token request. As a result, when requesting the token, some identity providers failed to return an `id_token` or a `refresh_token`. This led to the software triggering an exception upon attempting to renew the access_token, causing it to expire after approximately an hour.

To address this issue, the `openid` scope and the `offline_access` scope are now consistently included in the token request. However, in certain cases, particularly with OpenIddict, a new issue arises. Authentication causes an issue: "The 'scope' parameter is not valid in this context."

## How to fix it:
Disable the check in `Program.cs` of the OpenidDict server:

```csharp
options
   .RemoveEventHandler(OpenIddictServerHandlers.Exchange.ValidateScopeParameter.Descriptor);
```

Check out an example-OpenIddict-server here: https://github.com/thecloudnativewebapp/OidcProxy.Net/tree/main/docs/demos/spa-bffs/openiddict/OpenIdDictServer
