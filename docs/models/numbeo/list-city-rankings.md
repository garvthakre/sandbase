# Numbeo List City Rankings API: pricing, parameters and code examples

`numbeo/list-city-rankings` · data API · Numbeo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/numbeo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=numbeo%2Flist-city-rankings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get city cost of living rankings with comparative indices for rent, groceries, and purchasing power. Filter by country, UN region, and release period.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=numbeo%2Flist-city-rankings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=numbeo%2Flist-city-rankings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "numbeo/list-city-rankings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('numbeo/list-city-rankings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("numbeo/list-city-rankings", {});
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
	result, err := c.Run(ctx, "numbeo/list-city-rankings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/numbeo/list-city-rankings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows per page (client-side window over the single ranking page Numbeo serves). Default 100.  |
| `offset` | number |  | 0-based row offset; pass the returned next_offset to continue.  |
| `region` | string |  | UN M49 region filter: 002 Africa, 019 America, 142 Asia, 150 Europe, 009 Oceania. Default: worldwide.  |
| `country` | string |  | Keep only rows whose country equals this name (case-insensitive, as Numbeo prints it, e.g. "Germany", "United States"; not an ISO code). Numbeo's current index lists only cities with enough recent entries, so a country…  |
| `release` | string |  | Numbeo release: "current" (rolling index, updated continuously) or a semi-annual snapshot "YYYY" / "YYYY-mid" (2009 .. 2026-mid; mid-year snapshots start in 2014). Pattern: ^(current\|20[0-9]{2}(-mid)?)$.  |

## Details

This API returns Numbeo's cost of living rankings by city, providing comparative indices for rent, groceries, restaurants, and local purchasing power benchmarked against New York City (baseline 100). Requests can retrieve the current rolling index or historical semi-annual releases, with optional filters for country, UN M49 region, and pagination.

### Use cases

- Compare cost of living and rent indices across cities within a specific country like Germany or Japan.
- Benchmark European cities using historical semi-annual releases such as 2024-mid.
- Identify the most affordable metropolitan areas in a specific UN region using M49 codes.
- Shortlist global relocation destinations ranked by local purchasing power.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/numbeo/list-city-rankings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Keep only rows whose country equals this name (case-insensitive, as Numbeo prints it, e.g. "Germany", "United States"; not an ISO code). Numbeo's current index lists only cities with enough recent entries, so a country can be absent there but present in a semi-annual release (e.g. Nigeria: no current row, Lagos in 2025-mid). No matching row returns not_found. |
| `limit` | number | No | Rows per page (client-side window over the single ranking page Numbeo serves). Default 100. |
| `offset` | number | No | 0-based row offset; pass the returned next_offset to continue. |
| `region` | string | No | UN M49 region filter: 002 Africa, 019 America, 142 Asia, 150 Europe, 009 Oceania. Default: worldwide. |
| `release` | string | No | Numbeo release: "current" (rolling index, updated continuously) or a semi-annual snapshot "YYYY" / "YYYY-mid" (2009 .. 2026-mid; mid-year snapshots start in 2014). Pattern: ^(current/20[0-9]{2}(-mid)?)$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country_filter": null,
  "next_offset": 100,
  "observed_at_ms": 1798474711887,
  "offset": 0,
  "region": null,
  "release": "current",
  "rows": [
    {
      "city": "George Town",
      "city_slug": "George-Town-Cayman-Islands",
      "cost_of_living_index": 119.4,
      "cost_of_living_plus_rent_index": 93.9,
      "country": "Cayman Islands",
      "groceries_index": 126.9,
      "local_purchasing_power_index": 165.5,
      "rank": 1,
      "rent_index": 66.4,
      "restaurant_price_index": 99.5,
      "url": "https://www.numbeo.com/cost-of-living/in/George-Town-Cayman-Islands"
    }
  ],
  "title": "Current Cost of Living Index",
  "total": 527,
  "url": "https://www.numbeo.com/cost-of-living/rankings_current.jsp"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total count of ranked cities matching the applied release and geographical filters. |
| `next_offset` | The 0-based row index to pass into the next request to fetch the subsequent page of cities. |
| `rows[].rank` | Numerical rank of the city sorted by overall cost of living index. |
| `rows[].city` | Name of the ranked city. |
| `rows[].country` | Country where the city is located, matching Numbeo's display name. |
| `rows[].cost_of_living_index` | Consumer goods cost index excluding rent, relative to New York City (NYC = 100). |
| `rows[].rent_index` | Estimated apartment rent cost index relative to New York City (NYC = 100). |
| `rows[].groceries_index` | Estimated grocery price index relative to New York City (NYC = 100). |
| `rows[].local_purchasing_power_index` | Relative purchasing power of typical net salaries in that city compared to New York City (NYC = 100). |

### Notes

- Pagination is controlled using limit (default 100) and offset; pass the returned next_offset to iterate through all rows.
- The country filter requires full country names as displayed by Numbeo (e.g., 'United States' or 'Germany') rather than ISO country codes.
- The release parameter supports 'current' for the rolling index, or historical snapshots formatted as 'YYYY' or 'YYYY-mid' (available from 2009 onwards, with mid-year editions starting in 2014).
- For nationwide aggregated rankings instead of city breakdowns, use [numbeo/list-country-rankings](list-country-rankings.md).
- Data comes from Numbeo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/numbeo/list-city-rankings.json`](../../../catalog/models/numbeo/list-city-rankings.json) · Store page: https://www.sandbase.ai/model/numbeo/list-city-rankings
