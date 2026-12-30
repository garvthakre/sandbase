# Box Office Mojo All Time Grosses API: pricing, parameters and code examples

`boxofficemojo/all-time-grosses` · data API · Box Office Mojo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/box-office-mojo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boxofficemojo%2Fall-time-grosses#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

scope domestic (default) or worldwide; offset 0, 200, 400...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boxofficemojo%2Fall-time-grosses#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boxofficemojo%2Fall-time-grosses#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boxofficemojo/all-time-grosses"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boxofficemojo/all-time-grosses', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boxofficemojo/all-time-grosses", {});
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
	result, err := c.Run(ctx, "boxofficemojo/all-time-grosses", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/boxofficemojo/all-time-grosses` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `scope` | string |  | Scope.  |
| `offset` | number |  | Offset.  |

## Details

This API retrieves Box Office Mojo's ranked list of all-time highest-grossing films, returning 200 records per page. Users can query either domestic lifetime grosses or worldwide totals with domestic and international breakdown percentages. Requests accept pagination via an offset and a scope parameter to select between domestic and worldwide charts.

### Use cases

- Build all-time box office leaderboards for film databases and entertainment portals.
- Track historical gross milestones and revenue records across top-performing films.
- Cross-reference all-time revenue rankings with IMDb identifiers for catalog enrichment.
- Analyze the domestic versus international revenue share splits for blockbuster titles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boxofficemojo/all-time-grosses" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `offset` | number | No | Offset. |
| `scope` | string | No | Scope. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "entries": [
    {
      "domestic": 968004171,
      "domestic_percent": null,
      "imdb_id": "tt22084616",
      "international": null,
      "international_percent": null,
      "rank": 1,
      "title": "Spider-Man: Brand New Day",
      "worldwide": null,
      "year": 2026
    }
  ],
  "next_offset": 200,
  "observed_at_ms": 1798475559588,
  "offset": 0,
  "scope": "domestic",
  "url": "https://www.boxofficemojo.com/chart/top_lifetime_gross/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `entries[].rank` | The all-time gross rank position of the film on the requested chart, starting at 1. |
| `entries[].title` | The release title of the film. |
| `entries[].imdb_id` | The unique IMDb title identifier, formatted with a 'tt' prefix followed by digits. |
| `entries[].year` | The release year of the film as a four-digit integer. |
| `entries[].domestic` | The lifetime domestic box office gross in US dollars. |
| `entries[].worldwide` | The lifetime worldwide box office gross in US dollars, populated when scope is worldwide and null when scope is domestic. |
| `entries[].domestic_percent` | The percentage of worldwide gross earned domestically, populated when scope is worldwide and null when scope is domestic. |
| `next_offset` | The offset value to provide for retrieving the next page of results, or null when viewing the final page. |
| `scope` | The requested ranking scope, either 'domestic' or 'worldwide'. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the ranking chart data was captured. |

### Notes

- Pagination proceeds in increments of 200 via the `offset` parameter (e.g., 0, 200, 400), and `next_offset` will be null when the final page is reached.
- The `scope` parameter defaults to 'domestic', leaving `worldwide`, `international`, `domestic_percent`, and `international_percent` null unless set to 'worldwide'.
- Use the returned `imdb_id` with [boxofficemojo/title](title.md) to fetch detailed box office profiles for individual films, or track annual totals using [boxofficemojo/yearly-chart](yearly-chart.md).
- Data comes from Box Office Mojo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boxofficemojo/all-time-grosses.json`](../../../catalog/models/boxofficemojo/all-time-grosses.json) · Store page: https://www.sandbase.ai/model/boxofficemojo/all-time-grosses
