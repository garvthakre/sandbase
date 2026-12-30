# Zumper rent research Markets API: pricing, parameters and code examples

`zumper/markets` · data API · Zumper rent research · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zumper-rent-research.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zumper%2Fmarkets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

First step: turn a place name into the `slug` that `market` and `trend` take, or list all covered markets.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zumper%2Fmarkets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zumper%2Fmarkets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zumper/markets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zumper/markets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zumper/markets", {});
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
	result, err := c.Run(ctx, "zumper/markets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/zumper/markets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string |  | Keep only cities or only neighborhoods.  |
| `limit` | number |  | Rows per enumeration page (ignored with `query`).  |
| `query` | string |  | Free text place name. Omit to enumerate all markets.  |
| `offset` | number |  | Enumeration start row (ignored with `query`). Use `next_offset` from the previous call to continue.  |

## Details

This API returns city and neighborhood records along with their rent-research identifiers and source URLs. It accepts an optional free-text search query to resolve place names, or pagination parameters to paginate through all covered locations. You can also filter results by location type.

### Use cases

- Resolve user-entered place names into standardized city or neighborhood market records.
- Retrieve the exact market slug required as input for the [zumper/market](market.md) and [zumper/trend](trend.md) endpoints.
- Enumerate all covered US and Canadian rental markets to build a localized coverage directory.
- Filter market catalogs to isolate specific record types such as only cities or only neighborhoods.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zumper/markets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Rows per enumeration page (ignored with `query`). |
| `offset` | number | No | Enumeration start row (ignored with `query`). Use `next_offset` from the previous call to continue. |
| `query` | string | No | Free text place name. Omit to enumerate all markets. |
| `type` | string | No | Keep only cities or only neighborhoods. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 49,
  "markets": [
    {
      "city": "Boston",
      "country": null,
      "lat": null,
      "lng": null,
      "name": "Beacon Hill",
      "record_type": "neighborhood",
      "slug": "boston-ma/beacon-hill",
      "source_url": "https://www.zumper.com/rent-research/boston-ma/beacon-hill",
      "state": "MA",
      "title": "Average Rent in Beacon Hill, Boston, MA"
    }
  ],
  "next_offset": 50,
  "observed_at_ms": 1798473683706,
  "offset": 0,
  "query": null,
  "type": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of market records returned in the current response batch. |
| `markets[].name` | The display name of the city or neighborhood. |
| `markets[].record_type` | The geographic classification of the record, such as city or neighborhood. |
| `markets[].slug` | The path identifier for the market, used to query downstream rent research endpoints. |
| `markets[].source_url` | The full canonical URL of the rent research page on Zumper. |
| `markets[].city` | The parent city associated with the record. |
| `markets[].state` | The two-letter postal abbreviation for the state or province. |
| `next_offset` | The offset value to pass into the next request to fetch the subsequent page of results. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the data was recorded. |

### Notes

- When `query` is provided, autocomplete mode is activated, and pagination parameters `limit` and `offset` are ignored.
- When enumerating without `query`, pass the returned `next_offset` into the `offset` parameter of the next request to step through the collection.
- The `slug` field can be passed directly to [zumper/market](market.md) or [zumper/trend](trend.md) to retrieve localized rent statistics and historical trends.
- Data comes from Zumper rent research and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zumper/markets.json`](../../../catalog/models/zumper/markets.json) · Store page: https://www.sandbase.ai/model/zumper/markets
