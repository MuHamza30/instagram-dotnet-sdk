
# Custom Query Parameter



Documentation for accessing and setting credentials for api_key.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| access_token | `string` | - | `AccessToken` | `AccessToken` |



**Note:** Auth credentials can be set using `ApiKeyCredentials` in the client builder and accessed through `ApiKeyCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```csharp
using InstagramAPI.Standard;
using InstagramAPI.Standard.Authentication;

namespace ConsoleApp;

InstagramAPIClient client = new InstagramAPIClient.Builder()
    .ApiKeyCredentials(
        new ApiKeyModel.Builder(
            "access_token"
        )
        .Build())
    .Build();
```


