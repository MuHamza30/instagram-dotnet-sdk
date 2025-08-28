# Likes

Manage likes

```csharp
LikesController likesController = client.LikesController;
```

## Class Name

`LikesController`

## Methods

* [Remove a Like on This Media by the Current User](../../doc/controllers/likes.md#remove-a-like-on-this-media-by-the-current-user)
* [Get a List of Users Who Have Liked This Media](../../doc/controllers/likes.md#get-a-list-of-users-who-have-liked-this-media)
* [Set a Like on This Media by the Current User](../../doc/controllers/likes.md#set-a-like-on-this-media-by-the-current-user)


# Remove a Like on This Media by the Current User

Remove a like on this media by the currently authenticated user.

```csharp
RemoveALikeOnThisMediaByTheCurrentUserAsync(
    string mediaId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mediaId` | `string` | Template, Required | The ID of the media resource. |

## Requires scope

### instagram_auth

`likes`

## Response Type

[`Task<Models.StatusResponse>`](../../doc/models/status-response.md)

## Example Usage

```csharp
string mediaId = "media-id8";
try
{
    StatusResponse result = await likesController.RemoveALikeOnThisMediaByTheCurrentUserAsync(mediaId);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Get a List of Users Who Have Liked This Media

Get a list of users who have liked this media.

```csharp
GetAListOfUsersWhoHaveLikedThisMediaAsync(
    string mediaId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mediaId` | `string` | Template, Required | The ID of the media resource. |

## Requires scope

### instagram_auth

`basic`, `public_content`

## Response Type

[`Task<Models.UsersInfoResponse>`](../../doc/models/users-info-response.md)

## Example Usage

```csharp
string mediaId = "media-id8";
try
{
    UsersInfoResponse result = await likesController.GetAListOfUsersWhoHaveLikedThisMediaAsync(mediaId);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Set a Like on This Media by the Current User

Set a like on this media by the currently authenticated user.

```csharp
SetALikeOnThisMediaByTheCurrentUserAsync(
    string mediaId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mediaId` | `string` | Template, Required | The ID of the media resource. |

## Requires scope

### instagram_auth

`likes`

## Response Type

[`Task<Models.StatusResponse>`](../../doc/models/status-response.md)

## Example Usage

```csharp
string mediaId = "media-id8";
try
{
    StatusResponse result = await likesController.SetALikeOnThisMediaByTheCurrentUserAsync(mediaId);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

