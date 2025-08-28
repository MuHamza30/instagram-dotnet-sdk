
# Tag Pagination Info

## Structure

`TagPaginationInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DeprecationWarning` | `string` | Optional | The deprication warning, if information is available |
| `MinTagId` | `string` | Optional | The min ID of a tag for the next page |
| `NextMaxId` | `string` | Optional | Depricated. Use min_tag_id instead |
| `NextMaxTagId` | `string` | Optional | The max ID of a tag for the next page |
| `NextMinId` | `string` | Optional | Depricated. Use max_tag_id instead |
| `NextUrl` | `string` | Optional | URL to retrieve next page of entries |

## Example (as JSON)

```json
{
  "deprecation_warning": "deprecation_warning0",
  "min_tag_id": "min_tag_id6",
  "next_max_id": "next_max_id2",
  "next_max_tag_id": "next_max_tag_id0",
  "next_min_id": "next_min_id2"
}
```

