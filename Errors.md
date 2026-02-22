# GCN-A-1701a00d8c56

> GCN-A-1701a00d8c56: Unable to start OidcProxy.Net. Invalid Auth0 Domain. Configure the domain in the appsettings.json or program.cs file and try again.

The OidcProxy is an authentication gateway. As a result, you must configure an identity provider (correctly) for it to start.

To bootstrap the BFF, load the identity provider configuration from the `appsettings.json`:

```csharp

//...
var builder = WebApplication.CreateBuilder(args);

var config = builder.Configuration.GetSection("Auth0");

builder.Services.AddOidcProxy(o =>
{
    o.ConfigureAuth0(config);
    
    //...
});
```

## How to reproduce this error

To reproduce the error, the `Domain` needs to be missing:

```json
  "Auth0": {
    "ClientId": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "Audience": "{yourAudience}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

Or empty

```json
  "Auth0": {
...
    "Domain": "",
...
  },
```

Or misspelled

```json
  "Auth0": {
...
    "Donain": "{yourDomain}",
...
  },
```

Or incorrect

```json
  "Auth0": {
...
    "Domain": "https://yourdomain.eu.auth0.com/",
...
  },
```

## Solution

Configure the domain correctly:

```json
  "Auth0": {
...
    "Domain": "example.eu.auth0.com",
...
  },
```

To find the correct value for `domain`

- Go to https://manage.auth0.com
- Under `Applications`, in the menu on the left, click `Applications`
- Select your application or create one
- Next, you'll see the following screen: ![](https://raw.githubusercontent.com/thecloudnativewebapp/GoCloudNative.Bff/main/docs/gocloudnative.org/content/integration-manuals/quickstarts/auth0/clientid-secret.png)
- Copy the `Domain`-value to appsettings.json

# GCN-A-fe95cf8c11ae

> GCN-A-fe95cf8c11ae: Unable to start OidcProxy.Net. Invalid audience. Configure the audience in the appsettings.json or program.cs file and try again.

The OidcProxy.Net is an authentication gateway. As a result, you must configure an identity provider (correctly) for it to start.

To bootstrap the Proxy, load the identity provider configuration from the `appsettings.json`:

```csharp

//...
var builder = WebApplication.CreateBuilder(args);

var config = builder.Configuration.GetSection("Auth0");

builder.Services.AddOidcProxy(o =>
{
    o.ConfigureAuth0(config);
    
    //...
});
```

In order to get an access token with a payload, you need to provide a value for `audience`.

## How to reproduce this error

To reproduce the error, the `Audience` needs to be missing:

```json
  "Auth0": {
    "ClientId": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "Domain": "{yourDomain}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

Or empty

```json
  "Auth0": {
...
    "Audience": "",
...
  },
```

Or misspelled

```json
  "Auth0": {
...
    "Audienc": "{yourDomain}",
...
  },
```

## Solution

Configure the domain correctly:

```json
  "Auth0": {
...
    "Audience": "https://www.mydomain.com/api/test",
...
  },
```

To find the correct value for `audience`

- Go to https://manage.auth0.com
- Under `Applications`, in the menu on the left, click `APIs`
- Select your API or create one
- Next, you'll see the following screen: ![](https://raw.githubusercontent.com/thecloudnativewebapp/GoCloudNative.Bff/main/docs/gocloudnative.org/content/integration-manuals/quickstarts/auth0/apis.png)
- Copy the `Identifier` to appsettings.json

# GCN-AZ-427413a281d9

> GCN-AZ-427413a281d9: Unable to start OidcProxy.Net. Invalid client_secret. Configure the client_secret in the appsettings.json or program.cs file and try again.

The OidcProxy.Net is an authentication gateway. As a result, you must configure an identity provider (correctly) for it to start.

To bootstrap the proxy, load the identity provider configuration from the `appsettings.json`:

```csharp
//...
var builder = WebApplication.CreateBuilder(args);

var config = builder.Configuration.GetSection("Azure");

builder.Services.AddOidcProxy(o =>
{
    o.ConfigureAzureAd(config);
    
    //...
});
```

## How to reproduce this error

To reproduce the error, the `ClientSecret` needs to be missing:

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "Authority": "https://{yourAuthority}",
    "TenantId": "{yourTenantId}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

or empty:

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "ClientSecret": "",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

or misspelled:

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "Client_Secret": "{yourClientSecret}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

or incorrect casing:

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "Clientsecret": "{yourClientSecret}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

## Solution
Configure the `ClientSecret` correctly:

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "TenantId": "{yourTenantId}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

and restart the BFF.

### How to find the ClientSecret in Azure

To find the correct value for the `ClientSecret` variable, 

* navigate to the Azure Portal, navigate to Azure Active Directory, and click `App Registrations` in the menu on the left. 
* Select your app registrations or create one. (If you don't have an app registration yet, follow [the Azure Active Directory Quickstart](https://bff.gocloudnative.org/integration-manuals/quickstarts/azuread/quickstart/))
* This is what the overview page of an `App registration` looks like:
![App Registration overview page](https://raw.githubusercontent.com/thecloudnativewebapp/GoCloudNative.Bff/main/docs/gocloudnative.org/content/integration-manuals/quickstarts/azuread/app-registration-overview.png)
* To create an app secret, click `Add a certificate or secret`. If you have done so already in the past, this link says `x certificates, x secrets`. Click it.
* Click `+ New client secret`, and copy the secret value to the `appsettings.json` file.

# GCN-AZ-42d458c58299

> GCN-AZ-42d458c58299: Unable to start OidcProxy.Net. Invalid TenantId. Configure the TenantId in the appsettings.json or program.cs file and try again.

The OidcProxy is an authentication gateway. As a result, you must configure an identity provider (correctly) for it to start.

To bootstrap the proxy, load the identity provider configuration from the `appsettings.json`:

```csharp

//...
var builder = WebApplication.CreateBuilder(args);

var config = builder.Configuration.GetSection("Azure");

builder.Services.AddOidcProxy(o =>
{
    o.ConfigureAzureAd(config);
    
    //...
});
```

## How to reproduce this error

To reproduce the error, the `ClientId` needs to be missing:

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

or empty:

```json
  "Oidc": {
...
    "TenantId": "",
...
  },
```

or misspelled:

```json
  "Oidc": {
...
    "TenandId": "",
...
  },
```

or incorrect casing:

```json
  "Oidc": {
...
    "tenantid": "",
...
  },
```

## Solution
Configure the `ClientId` correctly:

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "TenantId": "{yourTenantId}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

and restart the BFF.

### How to find the ClientId in Azure

To find the correct value for the `TenantId` variable, 

* navigate to the Azure Portal, navigate to Azure Active Directory, and click `App Registrations` in the menu on the left. 
* Select your app registrations or create one. (If you don't have an app registration yet, follow [the Azure Active Directory Quickstart](https://bff.gocloudnative.org/integration-manuals/quickstarts/azuread/quickstart/))
* This is what the overview page of an `App registration` looks like:
![App Registration overview page](https://raw.githubusercontent.com/thecloudnativewebapp/GoCloudNative.Bff/main/docs/gocloudnative.org/content/integration-manuals/quickstarts/azuread/app-registration-overview.png)
* Copy the `Directory (tenant) ID` value to the `appsettings.json` file.

# GCN-AZ-e9ba6693bb0e

> GCN-AZ-e9ba6693bb0e: Unable to start OidcProxy.Net. Invalid client_id. Configure the client_id in the appsettings.json or program.cs file and try again.

The OidcProxy is an authentication gateway. As a result, you must configure an identity provider (correctly) for it to start.

To bootstrap the proxy, load the identity provider configuration from the `appsettings.json`:

```csharp

//...
var builder = WebApplication.CreateBuilder(args);

var config = builder.Configuration.GetSection("Azure");

builder.Services.AddOidcProxy(o =>
{
    o.ConfigureAzureAd(config);
    
    //...
});
```

## How to reproduce this error

To reproduce the error, the `ClientId` needs to be missing:

```json
  "Oidc": {
    "ClientSecret": "{yourClientSecret}",
    "Authority": "https://{yourAuthority}",
    "TenantId": "{yourTenantId}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

or empty:

```json
  "Oidc": {
    "ClientId": "",
    "ClientSecret": "{yourClientSecret}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

or misspelled:

```json
  "Oidc": {
    "Client_Id": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

or incorrect casing:

```json
  "Oidc": {
    "Cliendid": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

## Solution
Configure the `ClientId` correctly:

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "TenantId": "{yourTenantId}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

and restart the BFF.

### How to find the ClientId in Azure

To find the correct value for the `ClientId` variable, 

* navigate to the Azure Portal, navigate to Azure Active Directory, and click `App Registrations` in the menu on the left. 
* Select your app registrations or create one. (If you don't have an app registration yet, follow [the Azure Active Directory Quickstart](https://bff.gocloudnative.org/integration-manuals/quickstarts/azuread/quickstart/))
* This is what the overview page of an `App registration` looks like:
![App Registration overview page](https://raw.githubusercontent.com/thecloudnativewebapp/GoCloudNative.Bff/main/docs/gocloudnative.org/content/integration-manuals/quickstarts/azuread/app-registration-overview.png)
* Copy the `Application (client) ID` value to the `appsettings.json` file.

# GCN-B-66b217e55cd6

> GCN-G-66b217e55cd6: Failed to start OidcProxy.Net. Registering multiple identity providers of the same type is not supported.

The OidcProxy was designed with extensibility in mind. We offer standard implementations for common identity providers. But we also want to allow integration with other identity providers.

Integrating with identity providers is done by implementing the `IIdentityProvider` interface and registring it like so:

```csharp
var builder = WebApplication.CreateBuilder(args);

var config = builder.Configuration
    .GetSection("Oidc")
    .Get<OpenIdConnectConfig>();

builder.Services.AddOidcProxy(o =>
{
    o.RegisterIdentityProvider<OpenIdConnectIdentityProvider, OpenIdConnectConfig>(config);
}
```

A shorthand for this is:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOidcProxy(o =>
{
    o.ConfigureOpenIdConnect(builder.Configuration.GetSection("Oidc"));
}
```

## How to reproduce the error

What causes this error is the fact that the same type of identityprovider is being configured more than once. Like so, for example:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOidcProxy(o =>
{
    o.ConfigureOpenIdConnect(builder.Configuration.GetSection("Idp1"));
    o.ConfigureOpenIdConnect(builder.Configuration.GetSection("Idp2")); // this line raises the error
}
```

## Solution
Registering the same type of identity provider multiple times is not supported yet. If you need this feature, please create an issue [here](https://github.com/thecloudnativewebapp/GoCloudNative.Bff/issues).

To resolve the error, remove one of the registrations:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOidcProxy(o =>
{
    o.ConfigureOpenIdConnect(builder.Configuration.GetSection("Idp1"));
    // ~~o.ConfigureOpenIdConnect(builder.Configuration.GetSection("Idp2"));~~ remove this line
}
```

# GCN-B-7072e626c679

> GCN-B-7072e626c679: Failed to start OidcProxy.Net. Registering the same options type is not supported.

# GCN-B-66b217e55cd6

> GCN-G-66b217e55cd6: Failed to start OidcProxy.Net. Registering multiple identity providers of the same type is not supported.

The OidcProxy.Net is built with extensibility in mind. We offer standard implementations for common identity providers. But we also want to allow integration with other identity providers.

Integrating with identityproviders is done by implementing the `IIdentityProvider` interface and registring it. To register it, you must provide a unique configuration object. This object is meant for configuration values and must be of a unique type per implementation of IIdentityProvider.

## How to reproduce the error

To reproduce the error, there there need to be at least two implementations of the `IIdentityProvider` interface which are registered with the same configuration object.

Example:

The `IIdentityProvider` implementations:

```csharp
public class FooIdentityProvider : IIdentityProvider
{
    // ...
}

public class BarIdentityProvider : IIdentityProvider
{
    // ...
}

public FooConfig 
{
    // ...
}
```

The exception is raised in `program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);

var config1 = builder.Configuration
    .GetSection("Foo")
    .Get<FooConfig>();

var config2 = builder.Configuration
    .GetSection("Bar")
    .Get<FooConfig>();

builder.Services.AddOidcProxy(o =>
{
    o.RegisterIdentityProvider<FooIdentityProvider, FooConfig>(config1, "foo");

    o.RegisterIdentityProvider<BarIdentityProvider, FooConfig>(config2, "bar"); 
    // This causes the error. You cannot use a config of the same type for
    // two different types of identity providers.
}
```

Another way to cause the issue is by configuring one of OidcProxy.Net's identity providers and use the config of it for your custom identity provider. For example:

```csharp
var builder = WebApplication.CreateBuilder(args);

var config1 = builder.Configuration
    .GetSection("Foo")
    .Get<OpenIdConnectConfig>();

builder.Services.AddOidcProxy(o =>
{
    o.ConfigureOpenIdConnect(builder.Configuration.GetSection("Oidc"));

    o.RegisterIdentityProvider<FooIdentityProvider, OpenIdConnectConfig>(config1, "foo");
    // This causes the error. You are registering a config of type `OpenIdConnectConfig` 
    // here for the second time. This is not supported
}
```

## Solution

Create a dedicated config class for every custom IIdentityProvider. Like so:


The `IIdentityProvider` implementations:

```csharp
public class FooIdentityProvider : IIdentityProvider
{
    // ...
}

public FooConfig 
{
    // ...
}

public class BarIdentityProvider : IIdentityProvider
{
    // ...
}

public BarConfig 
{
    // ...
}
```

The `program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);

var config1 = builder.Configuration
    .GetSection("Foo")
    .Get<FooConfig>();

var config2 = builder.Configuration
    .GetSection("Bar")
    .Get<BarConfig>();

builder.Services.AddOidcProxy(o =>
{
    o.RegisterIdentityProvider<FooIdentityProvider, FooConfig>(config1, "foo");
    o.RegisterIdentityProvider<BarIdentityProvider, BarConfig>(config2, "bar"); 
}
```

# GCN-B-f204c0800192

> GCN-G-f204c0800192: Failed to start OidcProxy.Net. Registering multiple TIdentityProvider types on the same endpoint is not supported. Remove one of the IdentityProviderConfigurations or configure another endpointName.

It is possible to configure multiple identity providers with OidcProxy.Net. This supports the following use case, for example:

Assume you are building a webshop. Customers log in to see the status of the orders via /my-account/login. They log in with Google via Auth0. Back-office employees log in to see what has been ordered so they can prepare the shipment. They log via /back-office/login. They log in via Azure Active directory.

To configure this, write the following code:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOidcProxy(o =>
{
    o.ConfigureAuth0(builder.Configuration.GetSection("Auth0"), "my-account");
    o.ConfigureAzureAd(builder.Configuration.GetSection("AzureAd"), "back-office");
}
```

## How to reproduce the error

What causes this error is the fact that multiple identityproviders have been registered on the same endpoint. There are two ways to reproduce this error. 

Scenario 1: Register multiple identityproviders without defining the endpoint explicitly:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOidcProxy(o =>
{
    o.ConfigureAuth0(builder.Configuration.GetSection("Auth0"));
    // This registers Auth0 
    // at the default endpoint: /account/login

    o.ConfigureAzureAd(builder.Configuration.GetSection("AzureAd"));
    // This registers Azure Active Directory 
    // at the default endpoint: /account/login
    // But Auth0 has already been registered at that endpoint
    // So, an exception is thrown.
}
```

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOidcProxy(o =>
{
    o.ConfigureAuth0(builder.Configuration.GetSection("Auth0"), "foo");
    // This registers Auth0 
    // at the default endpoint: /foo/login

    o.ConfigureAzureAd(builder.Configuration.GetSection("AzureAd"), "foo");
    // This registers Azure Active Directory 
    // at the default endpoint: /foo/login
    // But Auth0 has already been registered at that endpoint
    // So, an exception is thrown.
}
```

## Solution

Define the endpoints explicitly like in the first example.

# GCN-O-427413a281d9

> GCN-O-427413a281d9: Unable to start OidcProxy.Net. Invalid client_secret. Configure the client_secret in the appsettings.json or program.cs file and try again.

The OidcProxy.Net is an authentication gateway. As a result, you must configure an identity provider (correctly) for it to start.

To bootstrap the proxy, load the identity provider configuration from the `appsettings.json`:

```csharp

//...
var builder = WebApplication.CreateBuilder(args);

var config = builder.Configuration.GetSection("Oidc");

builder.Services.AddOidcProxy(o =>
{
    o.ConfigureOpenIdConnect(config);
    
    //...
});
```

## How to reproduce this error

To reproduce the error, the `ClientSecret` needs to be missing:

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

or empty:

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "ClientSecret": "",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

or misspelled:

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "Client_Secret": "{yourClientSecret}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

or incorrect casing:

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "Clientsecret": "{yourClientSecret}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

## Solution
Configure the `ClientSecret` correctly:

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

and restart the BFF.

# GCN-O-e0180c31edd7

> GCN-O-e0180c31edd7: Unable to start OidcProxy.Net. Invalid authority. Configure the authority in the appsettings.json or program.cs file and try again.

The OidcProxy.Net is an authentication gateway. As a result, you must configure an identity provider (correctly) for it to start.

To bootstrap the OidcProxy, load the identity provider configuration from the `appsettings.json`:

```csharp

//...
var builder = WebApplication.CreateBuilder(args);

var config = builder.Configuration.GetSection("Oidc");

builder.Services.AddOidcProxy(o =>
{
    o.ConfigureOpenIdConnect(config);
    
    //...
});
```

## How to reproduce this error

To reproduce the error, the `Authority` needs to be missing:

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

or empty:

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "Authority": "",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

or misspelled:

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "Autority": "https://yourauthority.com",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

or incorrect casing:

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "authority": "https://yourauthority.com",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

Most importantly: The Authority MUST be a valid URL. If you provide a value that isn't a URL, this exception will be thrown too.

These are invalid Authority values:

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "authority": "yourauthority.com",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

and

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "authority": "htp://yourauthority.com",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

## Solution
Configure the `Authority` correctly:

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "Authority": "https://yourauthority.com",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

and restart the OidcProxy.

# GCN-O-e9ba6693bb0e

> GCN-O-e9ba6693bb0e: Unable to start OidcProxy.Net. Invalid client_id. Configure the client_id in the appsettings.json or program.cs file and try again.

The OidcProxy is an authentication gateway. As a result, you must configure an identity provider (correctly) for it to start.

To bootstrap the OidcProxy, load the identity provider configuration from the `appsettings.json`:

```csharp

//...
var builder = WebApplication.CreateBuilder(args);

var config = builder.Configuration.GetSection("Oidc");

builder.Services.AddOidcProxy(o =>
{
    o.ConfigureOpenIdConnect(config);
    
    //...
});
```

## How to reproduce this error

To reproduce the error, the `ClientId` needs to be missing:

```json
  "Oidc": {
    "ClientSecret": "{yourClientSecret}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

or empty:

```json
  "Oidc": {
    "ClientId": "",
    "ClientSecret": "{yourClientSecret}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

or misspelled:

```json
  "Oidc": {
    "Client_Id": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

or incorrect casing:

```json
  "Oidc": {
    "Cliendid": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

## Solution
Configure the `ClientId` correctly:

```json
  "Oidc": {
    "CliendId": "{yourClientId}",
    "ClientSecret": "{yourClientSecret}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

and restart the OidcProxy.


# GCN-O-1700faa58fdf

> GCN-O-1700faa58fdf: Unable to start OidcProxy.Net. Invalid hostname. Configure the hostname in the appsettings.json or program.cs file and try again.

Upon successful authentication, the identity provider must redirect the user to the OidcProxy. It does so by using the `redirect_uri` that is provided by the OidcProxy in the /authorize request. The compose this `redirect_uri`, OidcProxy.Net must be aware of the URI where the proxy is hosted.

|| For security-reasons, from version 6.0.0 onwards, you must configure on what address the OidcProxy is hosted *explicitly*. 

To bootstrap the OidcProxy, load the identity provider configuration from the `appsettings.json`:

```csharp

//...
var builder = WebApplication.CreateBuilder(args);

var config = builder.Configuration.GetSection("Oidc");

builder.Services.AddOidcProxy(config);
```

## How to reproduce this error

To reproduce the error, the `Hostname` needs to be missing:

```json
{
  "Oidc": {
    "ClientId": "test",
    "ClientSecret": "{yourClientSecret}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
}
```

or empty:

```json
  "Hostname": "",
  "Oidc": {
    "ClientId": "test",
    "ClientSecret": "{yourClientSecret}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```


or incorrect casing:

```json
  "hostname": "https://foo.bar",
  "Oidc": {
    "ClientId": "test",
    "ClientSecret": "{yourClientSecret}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

## Solution
Configure the `Hostname` correctly:

```json
  "Hostname": "https://foo.bar",
  "Oidc": {
    "ClientId": "test",
    "ClientSecret": "{yourClientSecret}",
    "Authority": "https://{yourAuthority}",
    "Scopes": [
      "openid", "profile", "offline_access"
    ]
  },
```

and restart the OidcProxy.