# The Numbers Franchise Comparison API: pricing, parameters and code examples

`the-numbers/get-franchise` · data API · The Numbers · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/the-numbers.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=the-numbers%2Fget-franchise#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Compare the films of a series (Avatar, Star Wars, Marvel Cinematic Universe).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=the-numbers%2Fget-franchise#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=the-numbers%2Fget-franchise#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "the-numbers/get-franchise", "franchise": "Avatar"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('the-numbers/get-franchise', {'franchise': 'Avatar'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("the-numbers/get-franchise", {
  "franchise": "Avatar"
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
	result, err := c.Run(ctx, "the-numbers/get-franchise", sandbase.Params{
		"franchise": "Avatar",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/the-numbers/get-franchise` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `franchise` | string | yes | Franchise slug such as Avatar or Marvel-Cinematic-Universe, or its URL.  |

## Details

This API returns the complete list of films within a movie franchise along with individual and cumulative box office metrics. It provides release dates, production budgets, opening weekend earnings, and domestic and worldwide totals for each installment. Requests require either a franchise slug or a full franchise page URL.

### Use cases

- Evaluating the box office performance trajectory across sequential installments in a movie series.
- Comparing total franchise production budgets against cumulative worldwide box office returns.
- Tracking upcoming scheduled releases and release dates for future franchise entries.
- Benchmarking opening weekend earnings of specific films against the franchise's overall performance.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/the-numbers/get-franchise" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"franchise": "Avatar"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `franchise` | string | Yes | Franchise slug such as Avatar or Marvel-Cinematic-Universe, or its URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "franchise": "Avatar",
  "movies": [
    {
      "domestic_box_office": null,
      "opening_weekend": null,
      "production_budget": null,
      "release_date": "2031-12-17",
      "slug": "Avatar-5-(2031)",
      "title": "Avatar 5",
      "url": "https://www.the-numbers.com/movie/Avatar-5-(2031)",
      "worldwide_box_office": null
    }
  ],
  "observed_at_ms": 1798475611581,
  "slug": "Avatar",
  "source_url": "https://www.the-numbers.com/movies/franchise/Avatar",
  "totals": {
    "domestic_box_office": 1878371160,
    "production_budget": 1037000000,
    "worldwide_box_office": 6736994761
  },
  "url": "https://www.the-numbers.com/movies/franchise/Avatar"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of movies listed under the franchise. |
| `movies[].title` | The official title of the individual movie. |
| `movies[].release_date` | The theatrical release date formatted as YYYY-MM-DD. |
| `movies[].production_budget` | The reported production budget for the film in US dollars, or null if unannounced. |
| `movies[].opening_weekend` | The domestic opening weekend box office gross in US dollars, or null if unreleased. |
| `movies[].domestic_box_office` | The total domestic box office gross in US dollars, or null if unreleased. |
| `movies[].worldwide_box_office` | The total worldwide box office gross in US dollars, or null if unreleased. |
| `totals.production_budget` | The cumulative production budget across all reported movies in the franchise in US dollars. |
| `totals.worldwide_box_office` | The cumulative worldwide box office revenue across all reported movies in the franchise in US dollars. |

### Notes

- The franchise parameter accepts either a standard slug (such as "Avatar") or a complete URL (such as "https://www.the-numbers.com/movies/franchise/Avatar").
- Unreleased films or titles with unconfirmed budgets return null for financial fields.
- Franchise slugs can be discovered via [the-numbers/search-movies](search-movies.md) using the franchise_slug field.
- Detailed performance data for an individual title can be retrieved using [the-numbers/get-movie](get-movie.md) with the film's slug.
- Data comes from The Numbers and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/the-numbers/get-franchise.json`](../../../catalog/models/the-numbers/get-franchise.json) · Store page: https://www.sandbase.ai/model/the-numbers/get-franchise
