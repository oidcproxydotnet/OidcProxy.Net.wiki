# Quickstarts

## Angular Bff's

### OpenId Connect
### Auth0
### AzureAd

## Authentication Gateways

### OpenId Connect

To set up an authentication gateway using GoCloudNative.Bff.Authentication, execute the following commands:

```pwsh
dotnet new web
dotnet add package GoCloudNative.Bff.Authentication.OpenIdConnect
```

Use the following `appsettings.json`:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "Bff": {
    "LandingPage": "/account/me",
    "Oidc": {
      "ClientId": "bff",
      "ClientSecret": "secret",
      "Authority": "https://idsvrtst.azurewebsites.net/"
    },
    "ReverseProxy": {
      "Routes": {
        "api": {
          "ClusterId": "api",
          "Match": {
            "Path": "/api/{*any}"
          }
        }
      },
      "Clusters": {
        "api": {
          "Destinations": {
            "api/node1": {
              "Address": "https://yourapi/"
            }
          }
        }
      }
    }
  }
}
```

And use the following `program.cs`:

```csharp
using GoCloudNative.Bff.Authentication.ModuleInitializers;
using GoCloudNative.Bff.Authentication.OpenIdConnect;

var builder = WebApplication.CreateBuilder(args);

var config = builder.Configuration
    .GetSection("Bff")
    .Get<OidcBffConfig>();

builder.Services.AddBff(config);

var app = builder.Build();

app.UseBff();

app.Run();
```

### Auth0
### AzureAd
