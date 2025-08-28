
# Getting Started with Instagram API

## Introduction

Description of Instagram RESTful API.

Current limitations:

* Instagram service does not support [cross origin headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS)
  for security reasons, therefore it is not possible to use Swagger UI and make API calls directly from browser.
* Modification API requests (`POST`, `DELETE`) require additional security [scopes](https://instagram.com/developer/authorization/)
  that are available for Apps [created on or after Nov 17, 2015](http://instagram.com/developer/review/) and
  started in [Sandbox Mode](http://instagram.com/developer/sandbox/).
* Consider the [Instagram limitations](https://instagram.com/developer/limits/) for API calls that depends on App Mode.

**Warning:** For Apps [created on or after Nov 17, 2015](http://instagram.com/developer/changelog/) API responses
containing media objects no longer return the `data` field in `comments` and `likes` nodes.

Last update: 2015-11-28

Instagram Developer Documentation: [https://instagram.com/developer](https://instagram.com/developer)

## Install the Package

If you are building with .NET CLI tools then you can also use the following command:

```bash
dotnet add package InstagramSDK --version 1.0.0
```

You can also view the package at:
https://www.nuget.org/packages/InstagramSDK/1.0.0

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Environment | `Environment` | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| ApiKeyCredentials | [`ApiKeyCredentials`](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md) | The Credentials Setter for Custom Query Parameter |
| InstagramAuthCredentials | [`InstagramAuthCredentials`](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/auth/oauth-2-implicit-grant.md) | The Credentials Setter for OAuth 2 Implicit Grant |

The API client can be initialized as follows:

```csharp
using InstagramAPI.Standard;
using InstagramAPI.Standard.Authentication;
using InstagramAPI.Standard.Models;
using System.Collections.Generic;

namespace ConsoleApp;

InstagramAPIClient client = new InstagramAPIClient.Builder()
    .ApiKeyCredentials(
        new ApiKeyModel.Builder(
            "access_token"
        )
        .Build())
    .InstagramAuthCredentials(
        new InstagramAuthModel.Builder(
            "OAuthClientId",
            "OAuthRedirectUri"
        )
        .OAuthScopes(
            new List<OAuthScopeInstagramAuthEnum>
            {
                OAuthScopeInstagramAuthEnum.Basic,
                OAuthScopeInstagramAuthEnum.Comments,
            })
        .Build())
    .Environment(InstagramAPI.Standard.Environment.Production)
    .Build();
```

## Authorization

This API uses the following authentication schemes.

* [`api_key (Custom Query Parameter)`](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md)
* [`instagram_auth (OAuth 2 Implicit Grant)`](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/auth/oauth-2-implicit-grant.md)

## List of APIs

* [Users](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/controllers/users.md)
* [Relationships](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/controllers/relationships.md)
* [Media](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/controllers/media.md)
* [Comments](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/controllers/comments.md)
* [Likes](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/controllers/likes.md)
* [Tags](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/controllers/tags.md)
* [Locations](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/controllers/locations.md)
* [Geographies](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/controllers/geographies.md)

## SDK Infrastructure

### Configuration

* [HttpClientConfiguration](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/http-client-configuration.md)
* [HttpClientConfigurationBuilder](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md)
* [ProxyConfigurationBuilder](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/proxy-configuration-builder.md)

### HTTP

* [HttpCallback](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/http-callback.md)
* [HttpContext](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/http-context.md)
* [HttpRequest](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/http-request.md)
* [HttpResponse](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/api-exception.md)
* [ApiHelper](https://www.github.com/MuHamza30/instagram-dotnet-sdk/tree/1.0.0/doc/api-helper.md)

