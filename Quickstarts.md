# Quickstarts

## Angular Bff's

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

### OpenId Connect
### Auth0

To set up an ASPNET Core Angular BFF, execute the following commands first:

```pwsh
dotnet new angular
dotnet add package GoCloudNative.Bff.Authentication.Auth0
```

Create use the following appsettings.json file:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "ConnectionStrings": {
    "Redis": ""
  },
  "AllowedHosts": "*",
  "Bff": {
    "Auth0": {
      "ClientId": "{yourClientId}",
      "ClientSecret": "{yourClientSecret}",
      "Domain": "{yourDomain}",
      "Audience": "{yourAudience}",
      "FederatedLogout": false,
      "Scopes": [
        "openid",
        "profile",
        "offline_access"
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
              "Address": "http://localhost:8080/"
            }
          }
        }
      }
    }
  }
}
```

Use the following `Program.cs`:

```csharp
using GoCloudNative.Bff.Authentication.Auth0;
using GoCloudNative.Bff.Authentication.ModuleInitializers;

var builder = WebApplication.CreateBuilder(args);

// Add services to the container.

builder.Services.AddControllersWithViews();

var config = builder.Configuration
    .GetSection("Bff")
    .Get<Auth0BffConfig>();

builder.Services.AddBff(config);

var app = builder.Build();

if (!app.Environment.IsDevelopment())
{
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();

app.UseBff();

app.MapFallbackToFile("index.html");

app.Run();
```

Make sure traffic can reach the BFF by changing the `/clientapp/proxy.conf.js` to the following:

```javascript
const { env } = require('process');

const target = env.ASPNETCORE_HTTPS_PORT ? `https://localhost:${env.ASPNETCORE_HTTPS_PORT}` :
  env.ASPNETCORE_URLS ? env.ASPNETCORE_URLS.split(';')[0] : 'http://localhost:5861';

const PROXY_CONFIG = [
  {
    context: [
      "/api", // To forward requests to the api
      "/account" // To handle authentication-related requests
   ],
    target: target,
    secure: false,
    headers: {
      Connection: 'Keep-Alive'
    }
  }
]

module.exports = PROXY_CONFIG;
```

Run the site.

Check out a working sample here: https://github.com/thecloudnativewebapp/GoCloudNative.Bff/tree/main/docs/demos/spa-bffs/auth0/src

### AzureAd

## Authentication Gateways

The GoCloudNative.Bff.Authentication module can be utilised to set up an authentication gateway. When you do so, it will become a stateful reverse proxy. It authenticates end-users and manages a session. It forwards requests to downstream services and includes a Bearer token in the requests.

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
      "ClientId": "clientid",
      "ClientSecret": "secret",
      "Authority": "https://login.yoursite.com/"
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

To set up an authentication gateway using GoCloudNative.Bff.Authentication using Auth0, execute the following commands:

```pwsh
dotnet new web
dotnet add package GoCloudNative.Bff.Authentication.Auth0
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
using GoCloudNative.Bff.Authentication.Auth0;
using GoCloudNative.Bff.Authentication.ModuleInitializers;

var builder = WebApplication.CreateBuilder(args);

var config = builder.Configuration
    .GetSection("Bff")
    .Get<Auth0BffConfig>();

builder.Services.AddBff(config);

var app = builder.Build();

app.UseBff();

app.Run();
```

### AzureAd

To set up an authentication gateway using GoCloudNative.Bff.Authentication using Azure Active Directory, execute the following commands:

```pwsh
dotnet new web
dotnet add package GoCloudNative.Bff.Authentication.AzureAd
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
  "AzureAd": {
    "ClientId": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "TenantId": "{yourTenantId}",
    "DiscoveryEndpoint": "{https://login.microsoftonline.com/{tenantId}/v2.0/.well-known/openid-configuration}",
    "Scopes": [
      "openid", "profile", "offline_access", "https://yourDomain.onmicrosoft.com/test/api1"
    ]
  },
  "AllowedHosts": "*",
  "Bff": {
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
using GoCloudNative.Bff.Authentication.AzureAd;
using GoCloudNative.Bff.Authentication.ModuleInitializers;

var builder = WebApplication.CreateBuilder(args);

var aadConfig = builder.Configuration
    .GetSection("bff")
    .Get<AzureAdBffConfig>();

builder.Services.AddBff(aadConfig);

var app = builder.Build();

app.UseBff();
```
