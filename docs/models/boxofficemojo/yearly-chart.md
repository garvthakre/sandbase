# Box Office Mojo Yearly Chart API: pricing, parameters and code examples

`boxofficemojo/yearly-chart` · data API · Box Office Mojo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/box-office-mojo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boxofficemojo%2Fyearly-chart#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass year, and area (two-letter code) for an international market.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boxofficemojo%2Fyearly-chart#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boxofficemojo%2Fyearly-chart#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boxofficemojo/yearly-chart", "year": 1977}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boxofficemojo/yearly-chart', {'year': 1977})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boxofficemojo/yearly-chart", {
  "year": 1977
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
	result, err := c.Run(ctx, "boxofficemojo/yearly-chart", sandbase.Params{
		"year": 1977,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/boxofficemojo/yearly-chart` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `area` | string |  | Two-letter market code; omit for domestic. Pattern: ^[A-Za-z]{2}$.  |
| `year` | number | yes | Year.  |

## Details

This API retrieves calendar-year box office charts showing theatrical release rankings and earnings for either the domestic market or a specified international territory. It requires a numerical year parameter and accepts an optional two-letter area code. The returned data details annual revenue, lifetime gross, peak theater counts, distributors, and release identifiers.

### Use cases

- Identifying the top-earning theatrical releases for a specific calendar year.
- Comparing a movie's earnings within a single calendar year against its total lifetime gross.
- Analyzing annual theatrical market share across different film distributors.
- Evaluating theatrical distribution reach using peak theater counts for annual releases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boxofficemojo/yearly-chart" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"year": 1977}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `area` | string | No | Two-letter market code; omit for domestic. Pattern: ^[A-Za-z]{2}$. |
| `year` | number | Yes | Year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "area": null,
  "entries": [
    {
      "distributor": "20th Century Fox",
      "estimated": false,
      "gross": 195666111,
      "max_theaters": 1750,
      "rank": 1,
      "release_date_label": "Wed May 25",
      "release_id": "rl2759034369",
      "title": "Star Wars: Episode IV - A New Hope",
      "total_gross": 307263857
    }
  ],
  "heading": "1977",
  "observed_at_ms": 1798475571311,
  "url": "https://www.boxofficemojo.com/year/1977/",
  "year": 1977
}
```

### Response fields

| Field | Meaning |
|---|---|
| `year` | The calendar year for which the box office rankings and grosses are reported. |
| `area` | The two-letter territory code if an international market was requested, or null for the domestic market. |
| `entries[].rank` | The numerical ranking of the release based on gross earnings within the specified calendar year. |
| `entries[].title` | The display title of the film release. |
| `entries[].gross` | Box office revenue earned strictly within the requested calendar year, represented as an integer. |
| `entries[].total_gross` | Cumulative lifetime box office revenue for the release across its entire run, represented as an integer. |
| `entries[].max_theaters` | The maximum number of theaters showing the film simultaneously. |
| `entries[].distributor` | The name of the studio or distribution company that released the film. |
| `entries[].release_date_label` | The opening date label formatted with an abbreviated weekday, month, and day. |
| `entries[].release_id` | The unique alphanumeric identifier for the theatrical release. |

### Notes

- Omit the `area` parameter to query the domestic market, or provide an ISO two-letter market code to query an international territory.
- The `gross` field only counts earnings accumulated during the specified calendar year, whereas `total_gross` includes revenue from prior or subsequent years.
- For combined global box office numbers instead of territory-specific data, use [boxofficemojo/worldwide-yearly-chart](worldwide-yearly-chart.md).
- Data comes from Box Office Mojo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boxofficemojo/yearly-chart.json`](../../../catalog/models/boxofficemojo/yearly-chart.json) · Store page: https://www.sandbase.ai/model/boxofficemojo/yearly-chart
