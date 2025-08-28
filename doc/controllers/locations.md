# Locations

Get information about locations

```csharp
LocationsController locationsController = client.LocationsController;
```

## Class Name

`LocationsController`

## Methods

* [Search for a Location by Geographic Coordinate](../../doc/controllers/locations.md#search-for-a-location-by-geographic-coordinate)
* [Get Information About a Location](../../doc/controllers/locations.md#get-information-about-a-location)
* [Get a List of Recent Media Objects From a Given Location](../../doc/controllers/locations.md#get-a-list-of-recent-media-objects-from-a-given-location)


# Search for a Location by Geographic Coordinate

Search for a location by geographic coordinate.

```csharp
SearchForALocationByGeographicCoordinateAsync(
    int? distance = null,
    string facebookPlacesId = null,
    string foursquareId = null,
    double? lat = null,
    double? lng = null,
    string foursquareV2Id = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `distance` | `int?` | Query, Optional | Default is 1000m (distance=1000), max distance is 5000. |
| `facebookPlacesId` | `string` | Query, Optional | Returns a location mapped off of a Facebook places id. If used, a Foursquare id and `lat`, `lng` are not required. |
| `foursquareId` | `string` | Query, Optional | Returns a location mapped off of a foursquare v1 api location id. If used, you are not required to use<br>`lat` and `lng`. Note that this method is deprecated; you should use the new foursquare IDs with V2 of their API. |
| `lat` | `double?` | Query, Optional | Latitude of the center search coordinate. If used, `lng` is required. |
| `lng` | `double?` | Query, Optional | Longitude of the center search coordinate. If used, `lat` is required. |
| `foursquareV2Id` | `string` | Query, Optional | Returns a location mapped off of a foursquare v2 api location id. If used, you are not required to use<br>`lat` and `lng`. |

## Requires scope

### instagram_auth

`public_content`

## Response Type

[`Task<Models.LocationSearchResponse>`](../../doc/models/location-search-response.md)

## Example Usage

```csharp
try
{
    LocationSearchResponse result = await locationsController.SearchForALocationByGeographicCoordinateAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Get Information About a Location

Get information about a location.

```csharp
GetInformationAboutALocationAsync(
    string locationId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locationId` | `string` | Template, Required | The location ID. |

## Requires scope

### instagram_auth

`public_content`

## Response Type

[`Task<Models.LocationInfoResponse>`](../../doc/models/location-info-response.md)

## Example Usage

```csharp
string locationId = "location-id0";
try
{
    LocationInfoResponse result = await locationsController.GetInformationAboutALocationAsync(locationId);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Get a List of Recent Media Objects From a Given Location

Get a list of recent media objects from a given location.

```csharp
GetAListOfRecentMediaObjectsFromAGivenLocationAsync(
    string locationId,
    long? minTimestamp = null,
    long? maxTimestamp = null,
    string minId = null,
    string maxId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locationId` | `string` | Template, Required | The location ID. |
| `minTimestamp` | `long?` | Query, Optional | Return media after this UNIX timestamp. |
| `maxTimestamp` | `long?` | Query, Optional | Return media before this UNIX timestamp. |
| `minId` | `string` | Query, Optional | Return media before this `min_id`. |
| `maxId` | `string` | Query, Optional | Return media after this `max_id`. |

## Requires scope

### instagram_auth

`public_content`

## Response Type

[`Task<Models.MediaListResponse>`](../../doc/models/media-list-response.md)

## Example Usage

```csharp
string locationId = "location-id0";
try
{
    MediaListResponse result = await locationsController.GetAListOfRecentMediaObjectsFromAGivenLocationAsync(locationId);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

