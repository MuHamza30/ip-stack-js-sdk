
# Location

## Structure

`Location`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `geonameId` | `number` | Required | - |
| `capital` | `string` | Required | - |
| `languages` | [`Language[]`](../../doc/models/language.md) | Required | - |
| `countryFlag` | `string` | Required | - |
| `countryFlagEmoji` | `string` | Required | - |
| `countryFlagEmojiUnicode` | `string` | Required | - |
| `callingCode` | `string` | Required | - |
| `isEu` | `boolean` | Required | - |

## Example (as JSON)

```json
{
  "geoname_id": 5368361,
  "capital": "Washington D.C.",
  "languages": [
    {
      "code": "en",
      "name": "English",
      "native": "English"
    }
  ],
  "country_flag": "https://assets.ipstack.com/flags/us.svg",
  "country_flag_emoji": "🇺🇸",
  "country_flag_emoji_unicode": "U+1F1FA U+1F1F8",
  "calling_code": "1",
  "is_eu": false
}
```

