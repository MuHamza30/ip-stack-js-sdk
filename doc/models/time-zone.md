
# Time Zone

## Structure

`TimeZone`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Required | - |
| `currentTime` | `string` | Required | - |
| `gmtOffset` | `number` | Required | - |
| `code` | `string` | Required | - |
| `isDaylightSaving` | `boolean` | Required | - |

## Example (as JSON)

```json
{
  "id": "America/Los_Angeles",
  "current_time": "2024-02-15T05:07:34-08:00",
  "gmt_offset": -28800,
  "code": "PST",
  "is_daylight_saving": false
}
```

