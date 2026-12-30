# BLS labor statistics Bls Top Picks API: pricing, parameters and code examples

`bls/bls-top-picks` · data API · BLS labor statistics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bls-labor-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bls%2Fbls-top-picks#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The cheapest way to find well-known series ids for a survey before calling bls_series; use bls_series_search for anything not in the curated list.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bls%2Fbls-top-picks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bls%2Fbls-top-picks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bls/bls-top-picks", "survey": "cu"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bls/bls-top-picks', {'survey': 'cu'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bls/bls-top-picks", {
  "survey": "cu"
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
	result, err := c.Run(ctx, "bls/bls-top-picks", sandbase.Params{
		"survey": "cu",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bls/bls-top-picks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `offset` | number |  | Skip this many picks; pass `next_offset` from the previous page.  |
| `survey` | string | yes | 2-letter survey abbreviation: cu (CPI), ce (national employment), la (local unemployment), sm (state and metro employment), ln (labor force), ap (average prices), wp (PPI), ... Pattern: ^[A-Za-z]{2}$.  |
| `state_fips` | string |  | 2-digit state FIPS code (06 California, 48 Texas). Only meaningful for state-level surveys such as la and sm. Pattern: ^[0-9]{2}$.  |

## Details

This API returns the curated top-picks list of popular series for a specific Bureau of Labor Statistics survey, providing human-readable titles alongside their corresponding series IDs. It requires a two-letter survey code such as 'cu' for Consumer Price Index or 'la' for Local Area Unemployment Statistics. For state-level programs, an optional two-digit state FIPS code can be supplied to filter series to a specific state.

### Use cases

- Discover standard Consumer Price Index series IDs without manual catalog lookups.
- Identify headline unemployment and payroll employment series for a specific state using its FIPS code.
- Populate application dropdown menus with curated, commonly monitored macroeconomic indicators.
- Collect target series IDs to feed into the [bls/bls-series](bls-series.md) endpoint for historical time series extraction.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bls/bls-top-picks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"survey": "cu"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `offset` | number | No | Skip this many picks; pass `next_offset` from the previous page. |
| `state_fips` | string | No | 2-digit state FIPS code (06 California, 48 Texas). Only meaningful for state-level surveys such as la and sm. Pattern: ^[0-9]{2}$. |
| `survey` | string | Yes | 2-letter survey abbreviation: cu (CPI), ce (national employment), la (local unemployment), sm (state and metro employment), ln (labor force), ap (average prices), wp (PPI), ... Pattern: ^[A-Za-z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 30,
  "next_offset": null,
  "observed_at_ms": 1798474742364,
  "offset": 0,
  "picks": [
    {
      "name": "U.S. city average, All items",
      "series_ids": [
        "CUUR0000SA0"
      ]
    }
  ],
  "source_url": "https://data.bls.gov/toppicks/getSeries?survey=cu",
  "state_fips": null,
  "survey": "cu",
  "total": 30
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of curated pick entries returned in the current page. |
| `next_offset` | The offset value to request the next page of results, or null if on the last page. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the top picks data was observed. |
| `offset` | The zero-based item index where the current page begins. |
| `picks[].name` | Human-readable descriptive label for the curated measure. |
| `picks[].series_ids[]` | BLS series identifier code string corresponding to the curated measure. |
| `survey` | The two-letter survey identifier code evaluated in the request. |
| `total` | Total number of curated series available for the given survey and state filter. |

### Notes

- The `survey` parameter accepts a two-letter survey code matching pattern `^[A-Za-z]{2}$` (e.g., `cu`, `ce`, `la`, `sm`, `ln`, `ap`, or `wp`).
- The `state_fips` parameter requires a two-digit string (e.g., `06` for California) and only applies to state-level surveys such as `la` and `sm`.
- Pagination is handled using `offset` and `limit`, with `next_offset` providing the token for subsequent pages.
- For BLS series not present in this curated top-picks list, search for IDs using [bls/bls-series-search](bls-series-search.md).
- Data comes from BLS labor statistics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bls/bls-top-picks.json`](../../../catalog/models/bls/bls-top-picks.json) · Store page: https://www.sandbase.ai/model/bls/bls-top-picks
