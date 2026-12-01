# 📨 Headers

| Value | Source |
| --- | --- |
| IP | `CF-Connecting-IP` |
| Country code | `CF-IPCountry` |
| Browser, OS, device | `User-Agent` |
| Languages | `Accept-Language` |
| Screen size | `X-Screen-Width`, `X-Screen-Height` |

`ParseClientInfo` reports the device as `Desktop`, `Mobile`, or `Tablet`. The operating system string comes from the user-agent parser. It is not normalized to a short name such as `iOS`.

`LookupIP` does not call a geolocation database. It returns a `Location` whose IP is the string you passed.
