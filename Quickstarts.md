# Quickstarts

## Angular Bffs

BFF is an abbreviation for Back-end for Front-End. In a dotnet ecosystem, an easy way to accomplish this is by using the dotnet Angular template (`dotnet new template`). This will create ASPNET Core runtime which serves the javascript files for the SPA. It even creates a REST endpoint which returns a weatherforecast.

By adding the `GoCloudNative.Authentication.Bff` package to this solution, the ASPNET Core runtime will start behaving like a reverse proxy. It will also become stateful, so that the user can authenticate. 

This is a sensible approach if you have a typical Angular application which uses one or more API's and you want to move token-exchange to the server-side. This will result in the following architecture:


```mermaid
C4Context
      title System Context diagram for a BFF that's used as an authentication gateway
      Enterprise_Boundary(b0, "Internet") {
        Person(endUser, "End-user")
 
        System(Idp, "Identity provider")

        Enterprise_Boundary(b1, "Dmz") {

          System(Bff, "ASPNET Core Angular Site + GoCloudNative.Authentication.Bff", "Authenticates and users and forwards their requests downstream")
          
          System(Api1, "Some API")
        }
      }


      BiRel(endUser, Bff, "Interacts with (via browser)")
      BiRel(endUser, Idp, "Authenticates")
      BiRel(Bff, Idp, "Requests authentication")
      BiRel(Bff, Api1, "Requests + ACCESS_TOKEN")
```

### Auth0

To set up an ASPNET Core Angular BFF, execute the following commands first:

```pwsh

# Step 1:
# Download and install the template-pack
dotnet new install OidcProxy.Net.Templates

# Step 2:
# Scaffold an Angular App + ASP.NET Core Identity-Aware BFF
dotnet new OidcProxy.Net.Angular --backend "https://api.myapp.com"
    --idp "https://idp.myapp.com"
    --clientId xyz
    --clientSecret abc

```

This generates an empty Angular site, hosted in an ASP.NET Core Web Application. The web application authenticates via the OidcProxy.

## Authentication Gateways

OidcProxy.Net can be utilised to set up an authentication gateway. When you do so, it will become a stateful reverse proxy. It authenticates end-users and manages a session. It forwards requests to downstream services and includes a Bearer token in the requests.

The following diagram shows how this pattern works:

```mermaid
C4Context
      title System Context diagram for a BFF that's used as an authentication gateway
      Enterprise_Boundary(b0, "Internet") {
        Person(endUser, "End-user")
 
        System(Idp, "Identity provider")

        Enterprise_Boundary(b1, "Dmz") {

          System(Bff, "Bff Authentication Gateway", "Authenticates and users and forwards their requests downstream")

          System_Boundary(b2, "'Downstream'") {
            System(Cdn, "CDN")
            System(Api1, "Some API")
            System(Api2, "Some API")
          }
        }
      }


      BiRel(endUser, Bff, "Interacts with (via browser)")
      BiRel(endUser, Idp, "Authenticates")
      BiRel(Bff, Idp, "Requests authentication")
      BiRel(Bff, Cdn, "DIST/*")
      BiRel(Bff, Api1, "Requests + ACCESS_TOKEN")
      BiRel(Bff, Api2, "Requests + ACCESS_TOKEN")
```

* The browser interacts with the BFF. The user navigates to the site where the BFF is hosted.
* The BFF forwards requests to downstream services.
* If the user has not authenticated, the user may be redirected to the identity provider to authenticate.
* When you are hosting an NX site, for example, the static content of the site can be loaded from the CDN.
* API requests are forwarded to downstream services. If the user has authenticated, these requests will contain a Bearer token.

To set this up, follow these instructions:

### OpenId Connect

To set up an authentication gateway using GoCloudNative.Bff.Authentication using IdentityServer or KeyCloak, execute the following commands:

```pwsh
# Step 1:
# Download and install the template-pack
dotnet new install OidcProxy.Net.Templates

# Step 2:
# Scaffold the proxy
dotnet new OidcProxy.Net--backend "https://api.myapp.com"
    --idp "https://idp.myapp.com"
    --clientId xyz
    --clientSecret abc
```

This generates an ASP.NET Core Web Application with the OidcProxy in it.

### Auth0

To set up an authentication gateway using OidcProxy.Net using Auth0, execute the following commands:

```pwsh
dotnet new web
dotnet add package OidcProxy.Net.Auth0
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
  "OidcProxy": {
    "LandingPage": "/account/me",
    "Auth0": {
      "ClientId": "{yourClientId}",
      "ClientSecret": "{yourClientSecret}",
      "Domain": "{yourDomain}",
      "Audience": "{yourAudience}",
      "Scopes": [
        "openid",
        "profile",
        "email"
      ]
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
using OidcProxy.Net.Auth0;
using OidcProxy.Net.ModuleInitializers;

var builder = WebApplication.CreateBuilder(args);

var config = builder.Configuration
    .GetSection("OidcProxy")
    .Get<Auth0ProxyConfig>();

builder.Services.AddAuth0Proxy(config);

var app = builder.Build();

app.UseAuth0Proxy();

app.Run();
```

### EntraId

To set up an authentication gateway using OidcProxy.Net using Microsoft EntraId, execute the following commands:

```pwsh
dotnet new web
dotnet add package OidcProxy.Net.EntraId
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
  "EntraId": {
    "ClientId": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "TenantId": "{yourTenantId}",
    "DiscoveryEndpoint": "{https://login.microsoftonline.com/{tenantId}/v2.0/.well-known/openid-configuration}",
    "Scopes": [
      "openid", "profile", "offline_access", "https://yourDomain.onmicrosoft.com/test/api1"
    ]
  },
  "AllowedHosts": "*",
  "OidcProxy": {
    "LandingPage": "/hello",
    "AzureAd": {
      "ClientId": "{yourClientId}",
      "ClientSecret": "{yourClientSecret}",
      "Scopes": [
        "openid",
        "profile",
        "offline_access",
        "https://foo.onmicrosoft.com/api/test/weatherforecast.read"
      ]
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
              "Address": "https://{your_api}/"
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
using OidcProxy.Net.EntraId;
using OidcProxy.Net.ModuleInitializers;

var builder = WebApplication.CreateBuilder(args);

var entraIdConfig = builder.Configuration
    .GetSection("OidcProxy")
    .Get<EntraIdProxyConfig>();

builder.Services.AddEntraIdProxy(entraIdConfig);

var app = builder.Build();

app.UseEntraIdProxy();
```
