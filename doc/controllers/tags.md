# Tags

Get information about tags

```csharp
TagsController tagsController = client.TagsController;
```

## Class Name

`TagsController`

## Methods

* [Search for Tags by Name](../../doc/controllers/tags.md#search-for-tags-by-name)
* [Get Information About a Tag Object](../../doc/controllers/tags.md#get-information-about-a-tag-object)
* [Get a List of Recently Tagged Media](../../doc/controllers/tags.md#get-a-list-of-recently-tagged-media)


# Search for Tags by Name

Search for tags by name.

```csharp
SearchForTagsByNameAsync(
    string q)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `q` | `string` | Query, Required | A valid tag name without a leading \#. (eg. snowy, nofilter) |

## Requires scope

### instagram_auth

`public_content`

## Response Type

[`Task<Models.TagSearchResponse>`](../../doc/models/tag-search-response.md)

## Example Usage

```csharp
string q = "q0";
try
{
    TagSearchResponse result = await tagsController.SearchForTagsByNameAsync(q);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Get Information About a Tag Object

Get information about a tag object.

```csharp
GetInformationAboutATagObjectAsync(
    string tagName)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tagName` | `string` | Template, Required | The tag name. |

## Requires scope

### instagram_auth

`public_content`

## Response Type

[`Task<Models.TagInfoResponse>`](../../doc/models/tag-info-response.md)

## Example Usage

```csharp
string tagName = "tag-name8";
try
{
    TagInfoResponse result = await tagsController.GetInformationAboutATagObjectAsync(tagName);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Get a List of Recently Tagged Media

Get a list of recently tagged media. Use the `max_tag_id` and `min_tag_id` parameters in the pagination
response to paginate through these objects.

```csharp
GetAListOfRecentlyTaggedMediaAsync(
    string tagName,
    int? count = null,
    string minTagId = null,
    string maxTagId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tagName` | `string` | Template, Required | The tag name. |
| `count` | `int?` | Query, Optional | Count of tagged media to return. |
| `minTagId` | `string` | Query, Optional | Return media before this `min_tag_id`. |
| `maxTagId` | `string` | Query, Optional | Return media after this `max_tag_id`. |

## Requires scope

### instagram_auth

`public_content`

## Response Type

[`Task<Models.TagMediaListResponse>`](../../doc/models/tag-media-list-response.md)

## Example Usage

```csharp
string tagName = "tag-name8";
try
{
    TagMediaListResponse result = await tagsController.GetAListOfRecentlyTaggedMediaAsync(tagName);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

