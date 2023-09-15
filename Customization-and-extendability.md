The GoCloudNative.Bff.Authentication module is built with extendability in mind. It is possible to:

* Implement a custom implementation of the authorization code grant which allows you to connect your BFF to any identity provider you like.
* Implement a claim-transformation module which allows you to filter and extend the claims that are displayed in the /me endpoint.
* Implement a authentication callback handler to process a successful authentication in any way you seem fit.


## Filtering the claims displayed in the /account/me endpoint

By default, this module displays all claims that are available in the `id_token` in the /account/me endpoint. If this does not fit your use-case, you can implement the `IClaimsTransformation` class as demonstrated in this code sample:

```csharp
using System.IdentityModel.Tokens.Jwt;
using GoCloudNative.Bff.Authentication.OpenIdConnect;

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
builder.Services.AddBff(config, o =>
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
using GoCloudNative.Bff.Authentication;

namespace Foobar;

public class CustomAuthenticationCallbackHandler : IAuthenticationCallbackHandler
{
    private readonly ILogger<CustomAuthenticationCallbackHandler> _logger;

    public CustomAuthenticationCallbackHandler(ILogger<CustomAuthenticationCallbackHandler> logger)
    {
        _logger = logger;
    }
    
    public async Task<IResult> OnAuthenticationFailed(HttpContext context, string defaultRedirectUrl)
    {
        _logger.LogInformation("Your custom log-entry");

        return Results.Redirect(defaultRedirectUrl);
    }

    public async Task<IResult> OnAuthenticated(HttpContext context, string defaultRedirectUrl)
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
builder.Services.AddBff(config, o =>
{
    o.AddAuthenticationCallbackHandler<TestAuthenticationCallbackHandler>();
});
```

