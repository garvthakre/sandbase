# Alaska Airlines Airports API: pricing, parameters and code examples

`alaskaair/airports` · data API · Alaska Airlines · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alaska-airlines.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=alaskaair%2Fairports#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate or filter stations by country, name prefix or Alaska-operated only.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=alaskaair%2Fairports#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=alaskaair%2Fairports#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "alaskaair/airports"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('alaskaair/airports', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("alaskaair/airports", {});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../sdk/go) and save as `main.go`. Run with `go run .`.

```go
package main

import (
	"context"
	"encoding/json"
	"log"
	"os"
	"time"

	sandbase "github.com/sandbaseai/sandbase/sdk/go"
)

func main() {
	c, err := sandbase.NewClient("")
	if err != nil {
		log.Fatal(err)
	}
	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Minute)
	defer cancel()
	result, err := c.Run(ctx, "alaskaair/airports", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/alaskaair/airports` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string |  | Case-insensitive match on the code or name.  |
| `country` | string |  | ISO 3166-1 alpha-2 filter, e.g. `US`. Pattern: ^[A-Za-z]{2}$.  |
| `alaska_only` | boolean |  | Alaska only.  |

## Details

This API returns the master list of worldwide airports supported by Alaska Airlines' booking network, including airport names, IATA codes, and direct-service indicators. It accepts optional filter parameters such as an ISO country code, a name or code search string, a flag for Alaska-operated stations, and a response limit.

### Use cases

- Populating airport dropdown lists and search inputs in booking applications.
- Filtering the station catalog to show only destinations operated directly by Alaska Airlines.
- Looking up the 3-letter IATA code and regional location for a given city.
- Auditing all supported arrival and departure airports within a specific country.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/alaskaair/airports" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `alaska_only` | boolean | No | Alaska only. |
| `country` | string | No | ISO 3166-1 alpha-2 filter, e.g. `US`. Pattern: ^[A-Za-z]{2}$. |
| `limit` | number | No | Limit. |
| `query` | string | No | Case-insensitive match on the code or name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "airports": [
    {
      "code": "AUH",
      "country": "AE",
      "is_alaska": false,
      "name": "Abu Dhabi",
      "region": "AE"
    }
  ],
  "count": 200,
  "observed_at_ms": 1798441201489,
  "source": "alaskaair.com",
  "total": 1443,
  "url": "https://www.alaskaair.com/search/api/etinfo"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `airports[]` | List of airport records matching the specified query filters. |
| `airports[].code` | Three-letter IATA airport code, such as AUH or DXB. |
| `airports[].country` | Two-letter ISO 3166-1 alpha-2 country code for the airport location. |
| `airports[].is_alaska` | Boolean indicating whether Alaska Airlines directly operates flights to the station. |
| `airports[].name` | City or airport station name. |
| `airports[].region` | Regional administrative code or country subdivision for the airport. |
| `count` | Total number of airport objects included in the current response. |
| `total` | Total number of airports matching the query criteria across the entire dataset. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the data was retrieved. |

### Notes

- The country filter requires a two-letter ISO 3166-1 alpha-2 format, such as US or AE.
- The query parameter performs a case-insensitive prefix or substring match against both the airport code and name.
- For terminal information, counter hours, and facility amenities, query the [alaskaair/airport-guide](airport-guide.md) API instead.
- Data comes from Alaska Airlines and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/alaskaair/airports.json`](../../../catalog/models/alaskaair/airports.json) · Store page: https://www.sandbase.ai/model/alaskaair/airports
