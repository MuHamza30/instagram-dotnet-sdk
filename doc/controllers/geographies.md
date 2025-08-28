# Geographies

Get geographies

```csharp
GeographiesController geographiesController = client.GeographiesController;
```

## Class Name

`GeographiesController`


# Get Recent Media From a Custom Geo-Id

**This endpoint is deprecated.**

Get recent media from a geography subscription that you created.

**Note:** You can only access Geographies that were explicitly created by your OAuth client. Check the
Geography Subscriptions section of the [real-time updates page](https://instagram.com/developer/realtime/).
When you create a subscription to some geography that you define, you will be returned a unique `geo-id` that
can be used in this query. To backfill photos from the location covered by this geography, use the
[media search endpoint](https://instagram.com/developer/endpoints/media/).

**Warning:** [Deprecated](http://instagram.com/developer/changelog/) for Apps created **on or after** Nov 17, 2015

```csharp
GetRecentMediaFromACustomGeoIdAsync(
    string geoId,
    int? count = null,
    string minId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `geoId` | `string` | Template, Required | The geography ID. |
| `count` | `int?` | Query, Optional | Max number of media to return. |
| `minId` | `string` | Query, Optional | Return media before this `min_id`. |

## Requires scope

### instagram_auth

`basic`

## Response Type

[`Task<Models.MediaListResponse>`](../../doc/models/media-list-response.md)

## Example Usage

```csharp
string geoId = "geo-id4";
try
{
    MediaListResponse result = await geographiesController.GetRecentMediaFromACustomGeoIdAsync(geoId);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

