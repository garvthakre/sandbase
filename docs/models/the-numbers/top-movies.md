# The Numbers Top Movies API: pricing, parameters and code examples

`the-numbers/top-movies` · data API · The Numbers · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/the-numbers.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=the-numbers%2Ftop-movies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Highest-grossing movies of all time or of a year.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=the-numbers%2Ftop-movies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=the-numbers%2Ftop-movies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "the-numbers/top-movies"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('the-numbers/top-movies', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("the-numbers/top-movies", {});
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
	result, err := c.Run(ctx, "the-numbers/top-movies", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/the-numbers/top-movies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Release year (basis released) or calendar year (basis earned); omit for all-time.  |
| `basis` | string |  | released (default): movies released in year ranked by total gross; earned: domestic gross taken during year, needs year and market domestic.  |
| `limit` | number |  | Rows to return, default 100.  |
| `market` | string |  | Default worldwide.  |

## Details

This API returns ranked lists of the top-grossing movies either of all time or for a specific release or calendar year. It filters records across worldwide, domestic, or international markets and ranks by total box office gross. All request parameters are optional, defaulting to an all-time worldwide ranking.

### Use cases

- Retrieve the top-grossing films of all time ranked by worldwide box office revenue.
- Compare domestic versus international box office earnings for top-performing movies in a specific release year.
- Track annual domestic box office performance based on revenue earned within a single calendar year.
- Obtain unique movie slugs to look up detailed financial data via downstream endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/the-numbers/top-movies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `basis` | string | No | released (default): movies released in year ranked by total gross; earned: domestic gross taken during year, needs year and market domestic. |
| `limit` | number | No | Rows to return, default 100. |
| `market` | string | No | Default worldwide. |
| `year` | number | No | Release year (basis released) or calendar year (basis earned); omit for all-time. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "basis": "released",
  "count": 100,
  "entries": [
    {
      "domestic_gross": 898471864,
      "domestic_share_pct": 30.5,
      "gross": 2942724663,
      "international_gross": 2044252799,
      "rank": 1,
      "slug": "Avengers-Endgame-(2019)",
      "title": "Avengers: Endgame",
      "title_truncated": false,
      "url": "https://www.the-numbers.com/movie/Avengers-Endgame-(2019)",
      "worldwide_gross": 2942724663
    }
  ],
  "market": "worldwide",
  "observed_at_ms": 1798475614673,
  "ranked_by": "Worldwide Box Office",
  "source_url": "https://www.the-numbers.com/box-office-records/worldwide/all-movies/cumulative/all-time",
  "title": "All-Time Top-Grossing Movies Worldwide",
  "year": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `basis` | Ranking calculation method, indicating whether films are ranked by total gross for their release year ("released") or revenue earned within that calendar year ("earned"). |
| `count` | Total number of movie records returned in the response array. |
| `entries[].rank` | Numerical position of the movie in the ranked box office list. |
| `entries[].title` | Full display title of the movie. |
| `entries[].slug` | Unique movie identifier string usable with the movie details endpoint. |
| `entries[].gross` | Primary ranking gross for the movie in US dollars for the selected market and basis. |
| `entries[].worldwide_gross` | Total worldwide box office earnings in US dollars. |
| `entries[].domestic_gross` | Total domestic box office earnings in US dollars. |
| `entries[].domestic_share_pct` | Percentage of total worldwide gross contributed by the domestic market. |
| `market` | Geographic market region evaluated for the list, such as "worldwide" or "domestic". |

### Notes

- When `basis` is set to `earned`, both `year` and `market` set to `domestic` are required.
- Omit `year` to fetch cumulative all-time rankings instead of year-specific results.
- The default response length is 100 entries, but you can restrict it using the `limit` parameter.
- Pass an item's `entries[].slug` into [the-numbers/get-movie](get-movie.md) to retrieve complete production and box office details.
- Data comes from The Numbers and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/the-numbers/top-movies.json`](../../../catalog/models/the-numbers/top-movies.json) · Store page: https://www.sandbase.ai/model/the-numbers/top-movies
