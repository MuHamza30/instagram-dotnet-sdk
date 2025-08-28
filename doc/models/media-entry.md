
# Media Entry

## Structure

`MediaEntry`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Attribution` | `string` | Optional | ??? Unknown ??? |
| `Caption` | [`CaptionData`](../../doc/models/caption-data.md) | Optional | - |
| `Comments` | [`CommentsCollection`](../../doc/models/comments-collection.md) | Optional | - |
| `CreatedTime` | `string` | Optional | Media creation UNIX timestamp |
| `Filter` | `string` | Optional | Filter of this media entry |
| `Id` | `string` | Optional | ID of a media entry |
| `Images` | [`ImagesData`](../../doc/models/images-data.md) | Optional | - |
| `Likes` | [`LikesCollection`](../../doc/models/likes-collection.md) | Optional | - |
| `Link` | `string` | Optional | Fixed URL of this media entry |
| `Location` | [`LocationInfo`](../../doc/models/location-info.md) | Optional | - |
| `Tags` | `List<string>` | Optional | List of tags assigned to this media |
| `Type` | [`TypeEnum?`](../../doc/models/type-enum.md) | Optional | Type of this media entry |
| `User` | [`UserShortInfo`](../../doc/models/user-short-info.md) | Optional | - |
| `UserHasLiked` | `bool?` | Optional | Indicates whether authenticated user has liked this media or not |
| `UsersInPhoto` | [`List<UserInPhoto>`](../../doc/models/user-in-photo.md) | Optional | Users located on this media entry |
| `Videos` | [`VideosData`](../../doc/models/videos-data.md) | Optional | - |

## Example (as JSON)

```json
{
  "attribution": "attribution8",
  "caption": {
    "created_time": "created_time4",
    "from": {
      "full_name": "full_name8",
      "id": "id2",
      "profile_picture": "profile_picture6",
      "username": "username2"
    },
    "id": "id4",
    "text": "text4"
  },
  "comments": {
    "count": 134,
    "data": [
      {
        "created_time": "created_time0",
        "from": {
          "full_name": "full_name8",
          "id": "id2",
          "profile_picture": "profile_picture6",
          "username": "username2"
        },
        "id": "id0",
        "text": "text0"
      },
      {
        "created_time": "created_time0",
        "from": {
          "full_name": "full_name8",
          "id": "id2",
          "profile_picture": "profile_picture6",
          "username": "username2"
        },
        "id": "id0",
        "text": "text0"
      },
      {
        "created_time": "created_time0",
        "from": {
          "full_name": "full_name8",
          "id": "id2",
          "profile_picture": "profile_picture6",
          "username": "username2"
        },
        "id": "id0",
        "text": "text0"
      }
    ]
  },
  "created_time": "created_time2",
  "filter": "filter2"
}
```

