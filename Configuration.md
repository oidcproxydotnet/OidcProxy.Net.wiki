# Configuration

Configure the GoCloudNative.Authentication.Bff using the following appsettings.json:

```json
{
  "Bff": {
    "LandingPage": "/welcome",
    "ErrorPage": "/oops",
    "SessionIdleTimeout": "00:30:00",
    "CustomHostName": "https://www.yoursite.org",
    "SessionCookieName": "foo.bar",
    "Oidc": {
      "ClientId": "{clienid}",
      "ClientSecret": "{clientsecret}",
      "Authority": "https://{authority}/"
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

## ErrorPage
## LandingPage
## SessionIdleTimeout
## CustomHostName
## SessionCookieName
## Oidc
## Auth0
## AzureAd
## Yarp