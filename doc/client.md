
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Environment | `Environment` | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| ApiKeyCredentials | [`ApiKeyCredentials`](auth/custom-query-parameter.md) | The Credentials Setter for Custom Query Parameter |
| InstagramAuthCredentials | [`InstagramAuthCredentials`](auth/oauth-2-implicit-grant.md) | The Credentials Setter for OAuth 2 Implicit Grant |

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

## Instagram APIClient Class

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

### Controllers

| Name | Description |
|  --- | --- |
| UsersController | Gets UsersController controller. |
| RelationshipsController | Gets RelationshipsController controller. |
| MediaController | Gets MediaController controller. |
| CommentsController | Gets CommentsController controller. |
| LikesController | Gets LikesController controller. |
| TagsController | Gets TagsController controller. |
| LocationsController | Gets LocationsController controller. |
| GeographiesController | Gets GeographiesController controller. |

### Properties

| Name | Description | Type |
|  --- | --- | --- |
| HttpClientConfiguration | Gets the configuration of the Http Client associated with this client. | [`IHttpClientConfiguration`](../doc/http-client-configuration.md) |
| Timeout | Http client timeout. | `TimeSpan` |
| Environment | Current API environment. | `Environment` |
| ApiKeyCredentials | Gets the credentials to use with ApiKey. | [`IApiKeyCredentials`](auth/custom-query-parameter.md) |
| InstagramAuthCredentials | Gets the credentials to use with InstagramAuth. | [`IInstagramAuthCredentials`](auth/oauth-2-implicit-grant.md) |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `GetBaseUri(Server alias = Server.Default)` | Gets the URL for a particular alias in the current environment and appends it with template parameters. | `string` |
| `ToBuilder()` | Creates an object of the Instagram APIClient using the values provided for the builder. | `Builder` |

## Instagram APIClient Builder Class

Class to build instances of Instagram APIClient.

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `HttpClientConfiguration(Action<`[`HttpClientConfiguration.Builder`](../doc/http-client-configuration-builder.md)`> action)` | Gets the configuration of the Http Client associated with this client. | `Builder` |
| `Timeout(TimeSpan timeout)` | Http client timeout. | `Builder` |
| `Environment(Environment environment)` | Current API environment. | `Builder` |
| `ApiKeyCredentials(Action<ApiKeyModel.Builder> action)` | Sets credentials for ApiKey. | `Builder` |
| `InstagramAuthCredentials(Action<InstagramAuthModel.Builder> action)` | Sets credentials for InstagramAuth. | `Builder` |

