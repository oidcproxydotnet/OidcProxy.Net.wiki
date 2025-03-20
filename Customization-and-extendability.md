The OidcProxy.Net module is built with extendability in mind. It is possible to:

* Implement a custom implementation of the authorization code grant which allows you to connect your app or API to any identity provider you like.
* Implement a claim-transformation module which allows you to filter and extend the claims that are displayed in the /me endpoint.
* Implement a authentication callback handler to process a successful authentication in any way you seem fit.

Table of contents:

* [Implementing a custom authentication handler](https://github.com/thecloudnativewebapp/OidcProxy.Net/wiki/Customization-and-extendability#implementing-a-custom-authentication-handler)
* [Implementing a custom Token Parser](https://github.com/thecloudnativewebapp/OidcProxy.Net/wiki/Customization-and-extendability#implementing-a-custom-token-parser)
* [Filtering the claims displayed in the /.auth/me endpoint](https://github.com/thecloudnativewebapp/OidcProxy.Net/wiki/Customization-and-extendability#filtering-the-claims-displayed-in-the-authme-endpoint)
* [Implementing a custom authentication callback handler](https://github.com/thecloudnativewebapp/OidcProxy.Net/wiki/Customization-and-extendability#implementing-a-custom-authentication-callback-handler)

--------------------------

## Implementing a custom authentication handler

This package has been built with extensibility in mind. This library does two things: It manages a session and it authenticates an end-user using the Authorization Code grant. Out of the box, we strongly recommend using the Authorization Code grant with PKCE and that's what we support out of the box.

However we identify two cases where there's a need for customisation:
* Not every identity provider is 100% OpenID Connect compliant. In those cases, this software doesn't work without modifications.
* Not every use-case justifies the complexity.

At the core of the OidcProxy.Net, there is the IIdentityProvider interface. It implements the OAuth2 “flow” as depicted in the following diagram:

![](https://raw.githubusercontent.com/thecloudnativewebapp/GoCloudNative.Bff/main/docs/gocloudnative.org/content/Diagrams/auth_code-sequence-diagram.png)

This is reflected in the IIdentityProvider interface which has the following signature:

```csharp
public interface IIdentityProvider
{
    Task<AuthorizeRequest> GetAuthorizeUrlAsync(string redirectUri);
    
    Task<TokenResponse> GetTokenAsync(string redirectUri, 
        string code, 
        string? codeVerifier);
    
    Task<TokenResponse> RefreshTokenAsync(string refreshToken);
    
    Task RevokeAsync(string token);
    
    Task<Uri> GetEndSessionEndpointAsync(string? idToken, 
        string baseAddress);
}
```

Assume you want to implement the authorization code flow to connect to a legacy OAuth2 authorization server. In that case, the implementation might look similar to this:

```csharp
using System.Text;
using OidcProxy.Net.IdentityProviders;
using Newtonsoft.Json.Linq;

namespace YourApp;

public class LegacyServerConfig
{
    public string Authority { get; set; }
    public string ClientId { get; set; }
}

public class LegacyIdentityProvider : IIdentityProvider
{
    private readonly LegacyServerConfig _config;
    private readonly HttpClient _httpClient;

    public LegacyIdentityProvider(LegacyServerConfig config, HttpClient httpClient)
    {
        _config = config;
        _httpClient = httpClient;
    }
    
    // Create the authorize URI here as defined in the OAuth2 RFC (https://www.rfc-editor.org/rfc/rfc6749#section-4.1.1)
    public Task<AuthorizeRequest> GetAuthorizeUrlAsync(string redirectUri)
    {
        const string uriFormat = "{0}/authorize?response_type=code&client_id={1}&state={2}&redirect_uri={3}&scope=openid+profile";
        var uri = string.Format(uriFormat, _config.Authority, _config.ClientId, "xyz", redirectUri);

        string? codeVerifier = null; // not applicable for legacy auth code flow

        var result = new AuthorizeRequest(new Uri(uri), codeVerifier);
        return Task.FromResult(result);
    }

    public async Task<TokenResponse> GetTokenAsync(string redirectUri, string code, string? codeVerifier)
    {
        _httpClient.DefaultRequestHeaders.Add("content-type", "application/x-www-form-urlencoded");

        const string requestBodyFormat = "grant_type=authorization_code&code={0}&client_id={1}&redirect_uri={2}";
        var requestBody = string.Format(requestBodyFormat, code, _config.ClientId, redirectUri);
        var requestContent = new StringContent(requestBody, Encoding.UTF8, "application/x-www-form-urlencoded");

        var requestUrl = $"{_config.Authority}/token";

        var response = await _httpClient.PostAsync(requestUrl, requestContent);
        var responseBody = await response.Content.ReadAsStringAsync();
        var responseJson = JObject.Parse(responseBody);

        return new TokenResponse(responseJson["access_token"].Value<string>(), 
            responseJson["id_token"].Value<string>(),
            responseJson["refresh_token"].Value<string>(), 
            DateTime.Now.AddSeconds(responseJson["expires_in"].Value<int>()));
    }

    public Task<TokenResponse> RefreshTokenAsync(string refreshToken)
    {
        // And so forth
        throw new NotImplementedException();
    }

    public Task RevokeAsync(string token)
    {
        // And so forth
        throw new NotImplementedException();
    }

    public Task<Uri> GetEndSessionEndpointAsync(string? idToken, string baseAddress)
    {
        // And so forth
        throw new NotImplementedException();
    }
}
```

This code demonstrates how to implement an Identity Provider. As demonstrated in this example, using the IIdentityProvider interface, you can implement OAuth2 in any way that fits your need.

After you have completed your implementation of the IIdentityProvider interface, you must register it. You can do so by writing the following `Program.cs`:

```csharp
using OidcProxy.Net.OpenIdConnect;
using OidcProxy.Net.ModuleInitializers;

var builder = WebApplication.CreateBuilder(args);

var config = var config = builder.Configuration
    .GetSection("OidcProxy")
    .Get<LegacyServerConfig>();

builder.Services.AddOidcProxy<LegacyIdentityProvider, LegacyServerConfig>(config);

var app = builder.Build();

app.UseRouting();

app.UseOidcProxy();

app.Run();
```

## Implementing a custom Token Parser

OidcProxy.Net supports identity providers that are compliant with the OpenId Connect specification out the box. But there are some situations which deviate from the standard. [Reference Tokens](https://identityserver4.readthedocs.io/en/latest/topics/reference_tokens.html) is a good example of this. 

In such a use-case, the `access_token` is not compliant with the [JWT specification](https://datatracker.ietf.org/doc/html/rfc7519). However, this is a valid use case we would want to support. 

That's why the OidcProxy has an interface called `ITokenParser`. This class can be used to convert an opaque string to a claims collection. The interface expects you to implement four things:

* Provide a method that converts the access token to a claims collection
* Provide a method that converts the id token to a claims collection
* Provide the name of the `name`-claim
* Provide the name of the `role`-claim

Implement the class like this:

```csharp
internal class YourTokenParserImplementation : ITokenParser
{
    public JwtPayload? ParseJwtPayload(string accessToken)
    {
        // In case of a reference query, you would query the Identity Provider to
        // obtain the user-info here and convert it to a claims collection

        // var claims = new[]
        // {
        //   new Claim("foo", "bar")
        // };
        // 
        // return new JwtPayload(claims);

        throw new NotImplementedException();
    }

    public JwtPayload? ParseIdToken(string idToken) 
    {
        // In case of a reference query, you would query the Identity Provider to
        // obtain the user-info here and convert it to a claims collection

        // var claims = new[]
        // {
        //   new Claim("foo", "bar")
        // };
        // 
        // return new JwtPayload(claims);

        throw new NotImplementedException();
    }
}
```

Bootstrap the class here:

```csharp
builder.Services.AddAuth0Proxy(config, o => o.AddTokenParser<YourTokenParserImplementation>());
```


## Filtering the claims displayed in the /.auth/me endpoint

By default, this module displays all claims that are available in the `id_token` in the /.auth/me endpoint. If this does not fit your use-case, you can implement the `IClaimsTransformation` class as demonstrated in this code sample:

```csharp
using System.IdentityModel.Tokens.Jwt;
using OidcProxy.Net.OpenIdConnect;

namespace Host;

public class MyClaimsTransformation : IClaimsTransformation
{
    public Task<object> Transform(JwtPayload payload)
    {
        var result = new
        {
            Sub = payload.Sub,
            Name = payload.Claims.Where(x => x.Type == "name").Select(x => x.Value).FirstOrDefault()
        };

        return Task.FromResult<object>(result);
    }
}
```

Bootstrap it in the `program.cs` like demonstrated in this snippet:

```csharp
builder.Services.AddOidcProxy(config, o =>
{
    o.AddClaimsTransformation<MyClaimsTransformation>();
});
```

The code in this sample overrides the default response and returns two claims instead: `sub` and `Name`. 

## Implementing a custom authentication callback handler

This functionality is built to support use-cases like:
* Your application may need to redirect the users to a user-specific landing-page after a succesfull login. 
* Your application needs to make a custom log-entry for auditing purposes

To achieve this, implement the following code:

```csharp
using OidcProxy.Net;

namespace Foobar;

public class CustomAuthenticationCallbackHandler : IAuthenticationCallbackHandler
{
    private readonly ILogger<CustomAuthenticationCallbackHandler> _logger;

    public CustomAuthenticationCallbackHandler(ILogger<CustomAuthenticationCallbackHandler> logger)
    {
        _logger = logger;
    }
    
    public async Task<IResult> OnAuthenticationFailed(HttpContext context, 
        string defaultLandingPage, 
        string? userPreferredLandingPage)
    {
        _logger.LogInformation("Your custom log-entry");

        return Results.Redirect(defaultRedirectUrl);
    }

    public override Task<IResult> OnAuthenticated(HttpContext context, 
        JwtPayload? payload,
        string defaultLandingPage, 
        string? userPreferredLandingPage)
    {
    {
        _logger.LogInformation("Your custom log-entry");
        
        return Results.Redirect(defaultRedirectUrl);
    }

    public Task OnError(HttpContext context, Exception e)
    {
        return Task.CompletedTask;
    }
}
```

And register the callback-handler in the `Program.cs` as demonstrated in the following snippet:

```csharp
builder.Services.AddOidcProxy(config, o =>
{
    o.AddAuthenticationCallbackHandler<TestAuthenticationCallbackHandler>();
});
```

## Applying custom redirect-logic

The OidcProxy uses a implementation of IRedirectUriFactory to determine what the `redirect_uri` of the authorize request. By default, the OidcProxy will redirect to https://{current-url}/.auth/login/redirect. However, in some cases (e.g. running virtual directories in IIS) that doesn't work. In that case, it is possible to override the `IRedirectUriFactory` like so:

```csharp
using OidcProxy.Net.OpenIdConnect;

namespace Your.App;

public class YourRedirectUriFctory : IRedirectUriFactory
{
    public string DetermineHostName(HttpContext context)
    {
        return "https://www.yourdomain.com/your-web-app";
    }

    public string DetermineRedirectUri(HttpContext context, PathString endpointName)
    {{
        return "https://www.yourdomain.com/your-web-app/.auth/login/redirect";
    }
}
```

Register your custom `IRedirectUriFactory`  in the `Program.cs` as demonstrated in the following snippet:

```csharp
builder.Services.AddOidcProxy(config!, o => o.AddRedirectUriFactory<YourRedirectUriFctory>());
```
