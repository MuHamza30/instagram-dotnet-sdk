# Comments

Manage comments

```csharp
CommentsController commentsController = client.CommentsController;
```

## Class Name

`CommentsController`

## Methods

* [Get a List of Recent Comments on a Media Object](../../doc/controllers/comments.md#get-a-list-of-recent-comments-on-a-media-object)
* [Create a Comment on a Media Object](../../doc/controllers/comments.md#create-a-comment-on-a-media-object)
* [Remove a Comment](../../doc/controllers/comments.md#remove-a-comment)


# Get a List of Recent Comments on a Media Object

Get a list of recent comments on a media object.

```csharp
GetAListOfRecentCommentsOnAMediaObjectAsync(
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

[`Task<Models.CommentsResponse>`](../../doc/models/comments-response.md)

## Example Usage

```csharp
string mediaId = "media-id8";
try
{
    CommentsResponse result = await commentsController.GetAListOfRecentCommentsOnAMediaObjectAsync(mediaId);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Create a Comment on a Media Object

Create a comment on a media object with the following rules:

* The total length of the comment cannot exceed 300 characters.
* The comment cannot contain more than 4 hashtags.
* The comment cannot contain more than 1 URL.
* The comment cannot consist of all capital letters.

```csharp
CreateACommentOnAMediaObjectAsync(
    string mediaId,
    string text)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mediaId` | `string` | Template, Required | The ID of the media resource. |
| `text` | `string` | Query, Required | Text to post as a comment on the media object as specified in `media-id`. |

## Requires scope

### instagram_auth

`comments`

## Response Type

[`Task<Models.StatusResponse>`](../../doc/models/status-response.md)

## Example Usage

```csharp
string mediaId = "media-id8";
string text = "text0";
try
{
    StatusResponse result = await commentsController.CreateACommentOnAMediaObjectAsync(
        mediaId,
        text
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Remove a Comment

Remove a comment either on the authenticated user's media object or authored by the authenticated user.

```csharp
RemoveACommentAsync(
    string mediaId,
    string commentId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mediaId` | `string` | Template, Required | The ID of the media resource. |
| `commentId` | `string` | Template, Required | The ID of the comment entry. |

## Requires scope

### instagram_auth

`comments`

## Response Type

[`Task<Models.StatusResponse>`](../../doc/models/status-response.md)

## Example Usage

```csharp
string mediaId = "media-id8";
string commentId = "comment-id0";
try
{
    StatusResponse result = await commentsController.RemoveACommentAsync(
        mediaId,
        commentId
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

