# Box Office Mojo Worldwide Yearly Chart API: pricing, parameters and code examples

`boxofficemojo/worldwide-yearly-chart` · data API · Box Office Mojo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/box-office-mojo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boxofficemojo%2Fworldwide-yearly-chart#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass year.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boxofficemojo%2Fworldwide-yearly-chart#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boxofficemojo%2Fworldwide-yearly-chart#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boxofficemojo/worldwide-yearly-chart", "year": 1977}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boxofficemojo/worldwide-yearly-chart', {'year': 1977})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boxofficemojo/worldwide-yearly-chart", {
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
	result, err := c.Run(ctx, "boxofficemojo/worldwide-yearly-chart", sandbase.Params{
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

Same call via the path form: `POST /v1/api/boxofficemojo/worldwide-yearly-chart` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number | yes | Year.  |

## Details

The Box Office Mojo Worldwide Yearly Chart API returns worldwide box office rankings and revenue breakdowns for movies released in a specified calendar year. It requires a four-digit year parameter to retrieve the corresponding chart. Each result includes the movie's rank, worldwide gross, and domestic versus international earnings and share percentages.

### Use cases

- Identify the highest-grossing films globally for a given release year.
- Compare the domestic and international revenue split for top annual releases.
- Retrieve release group identifiers to query deeper market-level breakdowns.
- Track historical global box office trends across different decades.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boxofficemojo/worldwide-yearly-chart" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"year": 1977}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `year` | number | Yes | Year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "entries": [
    {
      "domestic": 307263857,
      "domestic_percent": 100,
      "international": null,
      "international_percent": null,
      "rank": 1,
      "release_group_id": "gr22499845",
      "title": "Star Wars: Episode IV - A New Hope",
      "worldwide": 307263857
    }
  ],
  "heading": "1977 Worldwide Box Office",
  "observed_at_ms": 1798475569106,
  "url": "https://www.boxofficemojo.com/year/world/1977/",
  "year": 1977
}
```

### Response fields

| Field | Meaning |
|---|---|
| `year` | The four-digit calendar year for which the box office chart was retrieved. |
| `heading` | The display title for the retrieved yearly worldwide chart. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data was recorded. |
| `url` | The original web page URL on Box Office Mojo corresponding to this chart. |
| `entries[].rank` | The worldwide box office ranking of the film for the given year, starting at 1. |
| `entries[].title` | The release title of the film. |
| `entries[].release_group_id` | The unique alphanumeric identifier for the film's release group. |
| `entries[].worldwide` | Total worldwide gross earnings in US dollars. |
| `entries[].domestic` | Total domestic gross earnings in US dollars. |
| `entries[].domestic_percent` | The percentage of worldwide gross accounted for by domestic box office revenue. |

### Notes

- The input year must be provided as a number (e.g., 1977).
- International earnings and percentages can be null if international revenue data is unavailable for a release.
- Pass `entries[].release_group_id` into [boxofficemojo/release-group](release-group.md) to fetch detailed per-country box office breakdowns.
- Data comes from Box Office Mojo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boxofficemojo/worldwide-yearly-chart.json`](../../../catalog/models/boxofficemojo/worldwide-yearly-chart.json) · Store page: https://www.sandbase.ai/model/boxofficemojo/worldwide-yearly-chart
