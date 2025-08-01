
# M200 OK Hostname 1

## Structure

`M200OKHostname1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ip` | `string` | Required | - |
| `hostname` | `string` | Required | - |
| `type` | `string` | Required | - |
| `continentCode` | `string` | Required | - |
| `continentName` | `string` | Required | - |
| `countryCode` | `string` | Required | - |
| `countryName` | `string` | Required | - |
| `regionCode` | `string` | Required | - |
| `regionName` | `string` | Required | - |
| `city` | `string` | Required | - |
| `zip` | `string` | Required | - |
| `latitude` | `number` | Required | - |
| `longitude` | `number` | Required | - |
| `location` | [`Location4`](../../doc/models/location-4.md) | Required | - |
| `timeZone` | [`TimeZone`](../../doc/models/time-zone.md) | Required | - |
| `currency` | [`Currency`](../../doc/models/currency.md) | Required | - |
| `connection` | [`Connection`](../../doc/models/connection.md) | Required | - |

## Example (as JSON)

```json
{
  "ip": "72.229.28.185",
  "hostname": "072-229-028-185.res.spectrum.com",
  "type": "ipv4",
  "continent_code": "NA",
  "continent_name": "North America",
  "country_code": "US",
  "country_name": "United States",
  "region_code": "NY",
  "region_name": "New York",
  "city": "Manhattan",
  "zip": "10020",
  "latitude": 40.7589111328125,
  "longitude": -73.97901916503906,
  "location": {
    "geoname_id": 5125771,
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
  },
  "time_zone": {
    "id": "America/New_York",
    "current_time": "2024-02-26T12:38:37-05:00",
    "gmt_offset": -18000,
    "code": "EST",
    "is_daylight_saving": false
  },
  "currency": {
    "code": "USD",
    "name": "US Dollar",
    "plural": "US dollars",
    "symbol": "$",
    "symbol_native": "$"
  },
  "connection": {
    "asn": 12271,
    "isp": "Charter Communications Inc"
  }
}
```

