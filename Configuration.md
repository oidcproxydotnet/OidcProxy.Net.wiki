# Configuration

Configure the OidcProxy.Net using the following appsettings.json:

```json
{
  "OidcProxy": {
    "AlwaysRedirectToHttps": true,
    "AllowAnonymousAccess": false,
    "Mode": "Proxy",
    "EndpointName": "oidcproxy-endpoints/foo",
    "LandingPage": "/welcome",
    "EnableUserPreferredLandingPages": true,
    "AllowedLandingPages": [ "/welcome" , "/hello" ],
    "ErrorPage": "/oops",
    "SessionIdleTimeout": "00:30:00",
    "CustomHostName": "https://www.yoursite.org",
    "CookieName": "foo.bar",
    "NameClaim": "name",
    "RoleClaim": "role",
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

The following settings are ___optional___:

* AllowAnonymousAccess
* AllowedLandingPages
* AlwaysRedirectToHttps
* CookieName
* CustomHostName
* EnableUserPreferredLandingPages
* EndpointName
* ErrorPage
* LandingPage
* NameClaim
* RoleClaim
* SessionIdleTimeout

## AlwaysRedirectToHttps
The OidcProxy obtains access tokens using the [Authorization Code Grant](https://oauth.net/2/grant-types/authorization-code/). Consequently, the authorization server redirects to Proxy after the user has authenticated. Where to redirect to is defined in the initial authorize-request to the authorization server.

Since this redirect contains sensitive information, it is highly recommended never to redirect to an `http://` scheme. So, by default, OidcProxy.Net ensures the user is always redirected to `https://`. 

Example scenario: 
* A site runs on two urls: http://mysite.com and https://mysite.com.
* The user navigates http://mysite.com and clicks 'sign in'
* The user signs in
* The user is redirected to https://mysite.com

`AlwaysRedirectToHttps` is a boolean value that accepts null, `true`, and `false`.

## AllowAnonymousAccess
By default, the proxy allows access to any resource. However, the proxy can also be configured to deny any request by default and redirect the user to the sign-in page if the user hasn't authenticated yet. 

`AllowAnonymousAccess` is a boolean value and accepts the values `true` and `false`.

## EndpointName

By default, OidcProxy.Net uses the following endpoints to authenticate users and to end the http-session:

* [GET] /.auth/login (to initiate the authentication process)
* [GET] /.auth/login/callback (receives the authorization code from the Identity Provider)
* [GET] /.auth/me (user-info)
* [GET] /.auth/end-session (to initiate the end-session process)

Assume you need to change that address, you can use the `EndpointName` config option.

```json
{
   ...
    "EndpointName": "xyz/foo",
   ...
}
```

This will change the OidcProxy endpoints to the following:
* [GET] /xyz/foo/login 
* [GET] /xyz/foo/login/callback 
* [GET] /xyz/foo/me 
* [GET] /xyz/foo/end-session 

`EndPointName` is a string and accepts the values `null` and path strings without anchors and querystrings.

## ErrorPage

Configuring this setting is __optional__.

It is possible to configure a custom error page. This is the page the user will be redirected to when logging in to the identity provider fails. The identityprovider's error message will be included in the query string.

Assume the host address is `www.yoursite.com` and the following value has been configured for `ErrorPage`:

```json
{
   ...
   "ErrorPage": "/oops",
   ...
}
```

In this case, the user will be forwarded to the following URL when an error occurs while logging in: `https://www.yoursite.com/oops?error=foo&errordescription=lorum%20ipsum%20dolar%20sit%20amet`

`ErrorPage` is a string and it accepts `null` and a path to a page or an endpoint. It does not accept urls to another domain.

## LandingPage

Configuring this setting is __optional__. By default, after a successful login, the user is redirected to `/`.

Assume the host address is `www.yoursite.com` and the following value has been configured for `LandingPage`:
 
```json
{
   ...
   "LandingPage": "/welcome",
   ...
}
```

After a successful login, the user will be redirected to `https://www.yoursite.com/welcome`.

## Mode

By default, OidcProxy.Net forwards any request down stream using Yarp. However, it is also possible to disable this and use OidcProxy.Net to authenticate the end-user only. In this scenario, usually, calls down-stream are implemented explicitly. 

`Mode` is an enum and has two values: `Proxy` (default) and `AuthenticateOnly`.

## SessionIdleTimeout

Configuring this setting is __optional__. By default, a session will timeout after 20 minutes.

The `SessionIdleTimeout` is a timespan, to configure it, use the following JSON:

```json
{
   ...
   "SessionIdleTimeout": "00:30:00",
   ...
}
```

`SessionIdleTimeout` is a timespan. It accepts `null` and strings in this format: "hh:mm:ss"

## CustomHostName

Configuring this setting is __optional__.

To authenticate, the OidcProxy.Net module uses the Authorization Code grant with Proof Key for Code Exchange. This authentication triggers a redirect to the identity providers `/authorize` endpoint. This requestion _must_ contain a parameter called `redirect_uri`. This is the URI the user will be forwarded to after authenticating successfully. 

The value of the `redirect_uri` is generated automatically by the software. However, in some cases, this value may be incorrect. When the software is behind a reverse proxy for example. In such situations, it is likely that the hostname or the protocol (https/http) is incorrect. To force the software to use a given value, configure the following setting:

```JSON
{
   ...
   "CustomHostName", "https://www.yoursite.com",
   ...
}
```

`CustomHostName` is a Uri and accepts `null` and full fledged uris including the protocol (e.g. https://yoursite, http://yoursite.com)

## CookieName

Configuring this setting is __optional__. By default, the name of the cookie is `oidcproxy.cookie`. <ins>It is highly recommended to change this name</ins>. Preferably to something like a UUID/GUID. That way a potential attacker cannot collect any information about the way your application is built.

The OidcProxy.Net requires a HTTP session. This session will utilise a cookie. The name of this cookie is configurable. To change the name of the cookie, configure the following setting:

```JSON
{
   ...
   "SessionCookieName": "foo",
   ...
}
```

## NameClaim and RoleClaim

On authentication, the `access_token` is used to populate the `HttpContext.Current.User` object. However, not every `access_token` has the same claim structure. As a result, when you type `HttpContext.Current.User.Name` there is a possibility that it is empty or that it shows an ID. 

This is because, by default, OidcProxy uses the `sub` claim for the username. If this does not suit your needs, you can configure the claim to use to populate the `HttpContext.Current.User` object.

To populate the `HttpContext.Current.User` object, ASP.NET Core needs to know two things:
* What claim to use for the username
* What claim to use to determine the roles of the current user

Configure it by setting the following properties in the config:

```JSON
{
   ...
   "NameClaim": "my-custom-claim-name",
   "RoleClaim": "my-other-custom-claim-name",
   ...
}
```

## Oidc

To configure OpenId Connect, configure the following settings:

```JSON
{
   ...
   "Oidc": {
      "ClientId": "123abc",
      "ClientSecret": "$3cr3t",
      "Authority": "https://login.yoursite.com",
      "DiscoveryEndpoint": "/.well-known/openid-configuration",
      "Scopes": [
         "openid",
         "profile",
         "email",
      ],
      "PostLogoutRedirectEndpoint": "/bye"
   },
   ...
```

The following settings are __required__: 

* ClientId
* ClientSecret
* Authority

The following settings are __optional__:

* DiscoveryEndpoint
* Scopes
* PostLogoutRedirectEndpoint

## Auth0

To configure Auth0, configure the following settings:

```JSON
{
   ...
   "Auth0": {
      "ClientId": "123abc",
      "ClientSecret": "$3cr3t",
      "Domain": "test.eu.auth0.com",
      "Audience": "https://www.yoursite.com/api",
      "UseOidcLogoutEndpoint": false,
      "Scopes": [
         "openid",
         "profile",
         "email",
      ],
      "FederatedLogout": true
   }
   ...
}
```

The following settings are __required__:

* ClientId
* ClientSecret
* Domain
* Audience

The following settings are __optional__:

* Scopes
* FederatedLogout
* UseOidcLogoutEndpoint

When `UseOidcLogoutEndpoint` is set to `true`, the user will be redirected to the [OIDC logout](https://auth0.com/docs/authenticate/login/logout/log-users-out-of-auth0) endpoint in Auth0. Both options use the `PostLogoutRedirectEndpoint` option to build the Redirect Uri.

## EntraId

To configure EntraId, configure the following settings:

```JSON
{
   "EntraId": {
      "ClientId": "123abc",
      "ClientSecret": "$3cr3t",
      "Scopes": [
        "openid",
        "profile",
        "offline_access",
        "https://test.onmicrosoft.com/api/test/weatherforecast.read"
      ]
   }
}
```

All settings are required.

## Yarp

The OidcProxy.Net module is based on YARP. Therefor, you must provide a YARP configuration. To do so, use the YARP configuration file format: https://microsoft.github.io/reverse-proxy/articles/config-files.html#all-config-properties