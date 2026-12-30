# Alaska Airlines Airport Suggest API: pricing, parameters and code examples

`alaskaair/airport-suggest` · data API · Alaska Airlines · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alaska-airlines.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=alaskaair%2Fairport-suggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a city or partial name to IATA codes before `schedule` or `fare_search`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=alaskaair%2Fairport-suggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=alaskaair%2Fairport-suggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "alaskaair/airport-suggest", "query": "sea"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('alaskaair/airport-suggest', {'query': 'sea'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("alaskaair/airport-suggest", {
  "query": "sea"
});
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
	result, err := c.Run(ctx, "alaskaair/airport-suggest", sandbase.Params{
		"query": "sea",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/alaskaair/airport-suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | City, airport name or code prefix.  |
| `network` | string |  | Network.  |

## Details

This API returns airport and metropolitan area suggestions matching a partial city name, airport name, or IATA code. It accepts a search query string along with a network filter that selects between the standard codeshare route map and partner award networks.

### Use cases

- Autocompleting origin and destination inputs in flight booking interfaces.
- Resolving multi-airport metro codes into their individual constituent IATA airport codes.
- Looking up IATA codes from user-supplied city names before calling [alaskaair/schedule](schedule.md).
- Validating airport search terms prior to requesting price data from [alaskaair/fare-search](fare-search.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/alaskaair/airport-suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"network": "codeshare", "query": "sea"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `network` | string | No | Network. |
| `query` | string | Yes | City, airport name or code prefix. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "matches": [
    {
      "airports": [
        {
          "code": "SEA",
          "name": "Seattle, WA (SEA-Seattle/Tacoma Intl.)"
        }
      ],
      "code": "SA2",
      "is_metro": true,
      "name": "Seattle Area (All Airports)"
    }
  ],
  "network": "codeshare",
  "observed_at_ms": 1798442745290,
  "query": "sea",
  "source": "alaskaair.com",
  "url": "https://www.alaskaair.com/search/api/citySearch/lookup/codeshare/sea"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of matching airport or metro-area entities returned in the response. |
| `matches[].code` | The primary location identifier, representing either an individual IATA airport code or a metro area code (such as SA2 or LON). |
| `matches[].name` | Display name of the airport or metropolitan region. |
| `matches[].is_metro` | Boolean flag indicating whether the entity is a multi-airport metropolitan area rather than a single facility. |
| `matches[].airports[].code` | Three-letter IATA code for a specific airport belonging to the metropolitan area. |
| `matches[].airports[].name` | Full descriptive name of the member airport, including city, state, and terminal identification. |
| `network` | The route network evaluated for the query, such as codeshare. |
| `observed_at_ms` | Unix timestamp in milliseconds when the search query was executed. |
| `query` | The input prefix or search term submitted in the request. |

### Notes

- If no airport or metro area matches the input query, the API returns an empty list (`matches: []`) with a `count` of 0.
- The `network` parameter defaults to standard Alaska and codeshare routes, but can be set to broader partner or award maps.
- Use the resolved IATA codes from `matches[].code` or `matches[].airports[].code` as inputs for downstream endpoints like [alaskaair/fare-search](fare-search.md) and [alaskaair/schedule](schedule.md).
- Data comes from Alaska Airlines and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/alaskaair/airport-suggest.json`](../../../catalog/models/alaskaair/airport-suggest.json) · Store page: https://www.sandbase.ai/model/alaskaair/airport-suggest
