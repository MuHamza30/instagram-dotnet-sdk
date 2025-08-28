
# Relationship Info

## Structure

`RelationshipInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IncomingStatus` | [`IncomingStatusEnum?`](../../doc/models/incoming-status-enum.md) | Optional | Status of incoming relationship |
| `OutgoingStatus` | [`OutgoingStatusEnum?`](../../doc/models/outgoing-status-enum.md) | Optional | Status of outgoing relationship |
| `TargetUserIsPrivate` | `bool?` | Optional | Indicates whether target user is private or not |

## Example (as JSON)

```json
{
  "incoming_status": "requested_by",
  "outgoing_status": "follows",
  "target_user_is_private": false
}
```

