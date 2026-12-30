# Numbeo List Country Rankings API: pricing, parameters and code examples

`numbeo/list-country-rankings` · data API · Numbeo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/numbeo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=numbeo%2Flist-country-rankings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Compare countries' cost-of-living indices or find a country's rank.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=numbeo%2Flist-country-rankings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=numbeo%2Flist-country-rankings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "numbeo/list-country-rankings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('numbeo/list-country-rankings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("numbeo/list-country-rankings", {});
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
	result, err := c.Run(ctx, "numbeo/list-country-rankings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/numbeo/list-country-rankings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows per page (client-side window over the single ranking page Numbeo serves). Default 100.  |
| `offset` | number |  | 0-based row offset; pass the returned next_offset to continue.  |
| `region` | string |  | UN M49 region filter: 002 Africa, 019 America, 142 Asia, 150 Europe, 009 Oceania. Default: worldwide.  |
| `release` | string |  | Semi-annual release "YYYY" or "YYYY-mid" (2009 .. 2026-mid). Default: the latest release Numbeo shows. Pattern: ^20[0-9]{2}(-mid)?$.  |

## Details

This API returns country-level cost of living rankings and index metrics—including rent, groceries, restaurants, and local purchasing power—for a given semi-annual period. By default, it returns global rankings for the latest period, but queries can specify a historical release and filter by UN M49 region codes. Results are windowed using client-side pagination parameters.

### Use cases

- Compare relative living costs and purchasing power across countries within a specific continent or region.
- Track national cost-of-living index changes over time using historical semi-annual releases.
- Determine a country's global cost ranking to inform international salary benchmarks and relocation packages.
- Evaluate target countries for overseas operations based on component indices such as rent and grocery prices.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/numbeo/list-country-rankings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Rows per page (client-side window over the single ranking page Numbeo serves). Default 100. |
| `offset` | number | No | 0-based row offset; pass the returned next_offset to continue. |
| `region` | string | No | UN M49 region filter: 002 Africa, 019 America, 142 Asia, 150 Europe, 009 Oceania. Default: worldwide. |
| `release` | string | No | Semi-annual release "YYYY" or "YYYY-mid" (2009 .. 2026-mid). Default: the latest release Numbeo shows. Pattern: ^20[0-9]{2}(-mid)?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_offset": 100,
  "observed_at_ms": 1798474713155,
  "offset": 0,
  "region": null,
  "release": "2026-mid",
  "rows": [
    {
      "cost_of_living_index": 135.8,
      "cost_of_living_plus_rent_index": 122.1,
      "country": "Bermuda",
      "groceries_index": 149,
      "local_purchasing_power_index": 104.3,
      "rank": 1,
      "rent_index": 105.9,
      "restaurant_price_index": 136.8
    }
  ],
  "title": "Cost of Living Index by Country 2026 Mid-Year",
  "total": 152,
  "url": "https://www.numbeo.com/cost-of-living/rankings_by_country.jsp"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `release` | The semi-annual data release identifier, formatted as 'YYYY' or 'YYYY-mid'. |
| `total` | The total number of countries included in the ranking for the chosen release and region. |
| `next_offset` | The 0-based index offset to pass into the next request to retrieve the following page of records. |
| `rows[].rank` | The 1-based ranking of the country ordered by its overall cost of living index. |
| `rows[].country` | The standard name of the ranked country. |
| `rows[].cost_of_living_index` | The overall cost of living index relative to New York City, which is assigned a baseline value of 100. |
| `rows[].rent_index` | The estimated apartment rent price index relative to New York City. |
| `rows[].groceries_index` | The relative price index of grocery store food and supplies compared to New York City. |
| `rows[].local_purchasing_power_index` | The relative purchasing power of an average net salary in that country compared to New York City. |

### Notes

- Pagination is handled via `limit` (default 100) and `offset`; supply the returned `next_offset` value to fetch remaining rows.
- The `region` parameter accepts UN M49 codes, such as '002' (Africa), '019' (Americas), '142' (Asia), '150' (Europe), and '009' (Oceania).
- The `release` parameter accepts string values matching `^20[0-9]{2}(-mid)?$` spanning from 2009 up to the current release.
- For city-level comparisons or itemized local consumer prices, use [numbeo/list-city-rankings](list-city-rankings.md) or [numbeo/get-country-cost-of-living](get-country-cost-of-living.md).
- Data comes from Numbeo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/numbeo/list-country-rankings.json`](../../../catalog/models/numbeo/list-country-rankings.json) · Store page: https://www.sandbase.ai/model/numbeo/list-country-rankings
