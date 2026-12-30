# Box Office Mojo Top Opening Weekends API: pricing, parameters and code examples

`boxofficemojo/top-opening-weekends` · data API · Box Office Mojo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/box-office-mojo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boxofficemojo%2Ftop-opening-weekends#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

offset 0, 200, 400...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boxofficemojo%2Ftop-opening-weekends#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boxofficemojo%2Ftop-opening-weekends#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boxofficemojo/top-opening-weekends"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boxofficemojo/top-opening-weekends', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boxofficemojo/top-opening-weekends", {});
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
	result, err := c.Run(ctx, "boxofficemojo/top-opening-weekends", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/boxofficemojo/top-opening-weekends` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `offset` | number |  | Offset.  |

## Details

This endpoint returns an all-time ranking of the highest-grossing domestic movie opening weekends, returning 200 titles per page. It accepts an optional offset parameter to page through the complete historical ranking. Responses include opening gross amounts, lifetime domestic grosses, theater counts, per-theater averages, and distributor names.

### Use cases

- Benchmarking a new theatrical release's opening weekend against historical box office records.
- Evaluating distributor performance across the highest-earning domestic opening weekends.
- Analyzing the ratio between opening weekend earnings and total theatrical gross across genres and release windows.
- Tracking per-theater opening averages to identify high-density demand patterns.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boxofficemojo/top-opening-weekends" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `offset` | number | No | Offset. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "entries": [
    {
      "average": 90874,
      "distributor": "Walt Disney Studios Motion Pictures",
      "opening": 365317242,
      "percent_of_total": 57.3,
      "rank": 1,
      "release_date": "2026-12-18",
      "release_id": "rl2479981313",
      "theaters": 4020,
      "title": "Avengers: Doomsday",
      "total_gross": 637183377
    }
  ],
  "next_offset": 200,
  "observed_at_ms": 1798475563379,
  "offset": 0,
  "url": "https://www.boxofficemojo.com/chart/top_opening_weekend/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `entries[].rank` | The all-time ranking position based on opening weekend domestic gross, starting at 1. |
| `entries[].title` | The commercial release title of the film. |
| `entries[].release_id` | The Box Office Mojo identifier for the specific theatrical release. |
| `entries[].opening` | Total domestic box office earnings during the opening weekend in USD. |
| `entries[].total_gross` | Cumulative domestic box office gross across the entire theatrical run in USD. |
| `entries[].percent_of_total` | The percentage of the film's total domestic gross earned during its opening weekend. |
| `entries[].theaters` | The number of domestic theaters screening the film during its opening weekend. |
| `entries[].average` | Average opening weekend gross per theater in USD. |
| `entries[].release_date` | The domestic release date formatted as YYYY-MM-DD. |
| `next_offset` | The offset value for the next page of 200 entries, or null when the last page is reached. |

### Notes

- Pagination advances in increments of 200 using the `offset` parameter (e.g., 0, 200, 400), and `next_offset` returns null on the final page.
- Dates are formatted as YYYY-MM-DD strings, and financial values are represented as integers in whole US dollars.
- Use the `release_id` from any entry to query release-specific box office runs via [boxofficemojo/release](release.md).
- Data comes from Box Office Mojo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boxofficemojo/top-opening-weekends.json`](../../../catalog/models/boxofficemojo/top-opening-weekends.json) · Store page: https://www.sandbase.ai/model/boxofficemojo/top-opening-weekends
