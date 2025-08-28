# Media

Get information about media

```csharp
MediaController mediaController = client.MediaController;
```

## Class Name

`MediaController`

## Methods

* [Get a List of Currently Popular Media](../../doc/controllers/media.md#get-a-list-of-currently-popular-media)
* [Search for Media in a Given Area](../../doc/controllers/media.md#search-for-media-in-a-given-area)
* [Get Information About a Media Object](../../doc/controllers/media.md#get-information-about-a-media-object)
* [Get Information About a Media Object 1](../../doc/controllers/media.md#get-information-about-a-media-object-1)


# Get a List of Currently Popular Media

**This endpoint is deprecated.**

Get a list of what media is most popular at the moment. Can return mix of `image` and `video` types.

**Warning:** [Deprecated](http://instagram.com/developer/changelog/) for Apps created **on or after** Nov 17, 2015

```csharp
GetAListOfCurrentlyPopularMediaAsync()
```

## Requires scope

### instagram_auth

`basic`

## Response Type

[`Task<Models.MediaSearchResponse>`](../../doc/models/media-search-response.md)

## Example Usage

```csharp
try
{
    MediaSearchResponse result = await mediaController.GetAListOfCurrentlyPopularMediaAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Search for Media in a Given Area

Search for media in a given area. The default time span is set to 5 days. The time span must not exceed 7 days.
Defaults time stamps cover the last 5 days. Can return mix of `image` and `video` types.

```csharp
SearchForMediaInAGivenAreaAsync(
    double lat,
    double lng,
    long? minTimestamp = null,
    long? maxTimestamp = null,
    int? distance = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `lat` | `double` | Query, Required | Latitude of the center search coordinate. If used, `lng` is required. |
| `lng` | `double` | Query, Required | Longitude of the center search coordinate. If used, `lat` is required. |
| `minTimestamp` | `long?` | Query, Optional | A unix timestamp. All media returned will be taken later than this timestamp. |
| `maxTimestamp` | `long?` | Query, Optional | A unix timestamp. All media returned will be taken earlier than this timestamp. |
| `distance` | `int?` | Query, Optional | Default is 1km (distance=1000), max distance is 5km. |

## Requires scope

### instagram_auth

`public_content`

## Response Type

[`Task<Models.MediaSearchResponse>`](../../doc/models/media-search-response.md)

## Example Usage

```csharp
double lat = 78.08;
double lng = 89.38;
try
{
    MediaSearchResponse result = await mediaController.SearchForMediaInAGivenAreaAsync(
        lat,
        lng
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Get Information About a Media Object

This endpoint returns the same response as `GET /media/{media-id}`.

A media object's shortcode can be found in its shortlink URL. An example shortlink is
`http://instagram.com/p/D/`, its corresponding shortcode is `D`.

```csharp
GetInformationAboutAMediaObjectAsync(
    string shortcode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `shortcode` | `string` | Template, Required | The short code of the media resource. |

## Requires scope

### instagram_auth

`basic`, `public_content`

## Response Type

[`Task<Models.MediaEntryResponse>`](../../doc/models/media-entry-response.md)

## Example Usage

```csharp
string shortcode = "shortcode8";
try
{
    MediaEntryResponse result = await mediaController.GetInformationAboutAMediaObjectAsync(shortcode);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Get Information About a Media Object 1

Get information about a media object. The returned type key will allow you to differentiate between image and
video media.

**Note:** if you authenticate with an OAuth Token, you will receive the user_has_liked key which quickly tells
you whether the current user has liked this media item.

```csharp
GetInformationAboutAMediaObject1Async(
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

[`Task<Models.MediaEntryResponse>`](../../doc/models/media-entry-response.md)

## Example Usage

```csharp
string mediaId = "media-id8";
try
{
    MediaEntryResponse result = await mediaController.GetInformationAboutAMediaObject1Async(mediaId);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

