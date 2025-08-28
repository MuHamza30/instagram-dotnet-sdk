# Users

Get information about users

```csharp
UsersController usersController = client.UsersController;
```

## Class Name

`UsersController`

## Methods

* [Search for a User by Name](../../doc/controllers/users.md#search-for-a-user-by-name)
* [See the Authenticated User S Feed](../../doc/controllers/users.md#see-the-authenticated-user-s-feed)
* [See the List of Media Liked by the Authenticated User](../../doc/controllers/users.md#see-the-list-of-media-liked-by-the-authenticated-user)
* [Get Basic Information About a User](../../doc/controllers/users.md#get-basic-information-about-a-user)
* [Get the Most Recent Media Published by a User](../../doc/controllers/users.md#get-the-most-recent-media-published-by-a-user)


# Search for a User by Name

Search for a user by name.

```csharp
SearchForAUserByNameAsync(
    string q,
    int? count = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `q` | `string` | Query, Required | A query string. |
| `count` | `int?` | Query, Optional | Number of users to return. |

## Requires scope

### instagram_auth

`basic`

## Response Type

[`Task<Models.UsersInfoResponse>`](../../doc/models/users-info-response.md)

## Example Usage

```csharp
string q = "q0";
try
{
    UsersInfoResponse result = await usersController.SearchForAUserByNameAsync(q);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# See the Authenticated User S Feed

**This endpoint is deprecated.**

See the authenticated user's feed.

**Warning:** [Deprecated](http://instagram.com/developer/changelog/) for Apps created **on or after** Nov 17, 2015

```csharp
SeeTheAuthenticatedUserSFeedAsync(
    int? count = null,
    string minId = null,
    string maxId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `count` | `int?` | Query, Optional | Count of media to return. |
| `minId` | `string` | Query, Optional | Return media later than this `min_id`. |
| `maxId` | `string` | Query, Optional | Return media earlier than this `max_id`. |

## Requires scope

### instagram_auth

`basic`

## Response Type

[`Task<Models.MediaListResponse>`](../../doc/models/media-list-response.md)

## Example Usage

```csharp
try
{
    MediaListResponse result = await usersController.SeeTheAuthenticatedUserSFeedAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# See the List of Media Liked by the Authenticated User

See the list of media liked by the authenticated user. Private media is returned as long as the authenticated
user has permission to view that media. Liked media lists are only available for the currently authenticated
user.

```csharp
SeeTheListOfMediaLikedByTheAuthenticatedUserAsync(
    int? count = null,
    string maxLikeId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `count` | `int?` | Query, Optional | Count of media to return. |
| `maxLikeId` | `string` | Query, Optional | Return media liked before this id. |

## Requires scope

### instagram_auth

`basic`

## Response Type

[`Task<Models.MediaListResponse>`](../../doc/models/media-list-response.md)

## Example Usage

```csharp
try
{
    MediaListResponse result = await usersController.SeeTheListOfMediaLikedByTheAuthenticatedUserAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Get Basic Information About a User

Get basic information about a user. To get information about the owner of the access token, you can use
**self** instead of the `user-id`.

Security scope `public_content` is required to read information about other users.

```csharp
GetBasicInformationAboutAUserAsync(
    string userId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userId` | `string` | Template, Required | The ID of a user to get information about, or **self** to retrieve information about authenticated user. |

## Requires scope

### instagram_auth

`basic`, `public_content`

## Response Type

[`Task<Models.UserResponse>`](../../doc/models/user-response.md)

## Example Usage

```csharp
string userId = "user-id8";
try
{
    UserResponse result = await usersController.GetBasicInformationAboutAUserAsync(userId);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Not Found, user with such ID does not exist. | `ApiException` |


# Get the Most Recent Media Published by a User

Get the most recent media published by a user. To get the most recent media published by the owner of the
access token, you can use **self** instead of the `user-id`.

Security scope `public_content` is required to read information about other users.

```csharp
GetTheMostRecentMediaPublishedByAUserAsync(
    string userId,
    int? count = null,
    long? maxTimestamp = null,
    long? minTimestamp = null,
    string minId = null,
    string maxId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userId` | `string` | Template, Required | The ID of a user to get recent media of, or **self** to retrieve media of authenticated user. |
| `count` | `int?` | Query, Optional | Count of media to return. |
| `maxTimestamp` | `long?` | Query, Optional | Return media before this UNIX timestamp. |
| `minTimestamp` | `long?` | Query, Optional | Return media after this UNIX timestamp. |
| `minId` | `string` | Query, Optional | Return media later than this `min_id`. |
| `maxId` | `string` | Query, Optional | Return media earlier than this `max_id`. |

## Requires scope

### instagram_auth

`basic`, `public_content`

## Response Type

[`Task<Models.MediaListResponse>`](../../doc/models/media-list-response.md)

## Example Usage

```csharp
string userId = "user-id8";
try
{
    MediaListResponse result = await usersController.GetTheMostRecentMediaPublishedByAUserAsync(userId);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

