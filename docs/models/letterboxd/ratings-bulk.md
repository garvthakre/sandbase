# Letterboxd Ratings Bulk API: pricing, parameters and code examples

`letterboxd/ratings-bulk` · data API · Letterboxd · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/letterboxd.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=letterboxd%2Fratings-bulk#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Bulk extraction of Letterboxd average ratings from a list of film URLs, boxd.it links or slugs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=letterboxd%2Fratings-bulk#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=letterboxd%2Fratings-bulk#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "letterboxd/ratings-bulk", "films": ["interstellar", "fight-club"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('letterboxd/ratings-bulk', {'films': ['interstellar', 'fight-club']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("letterboxd/ratings-bulk", {
  "films": [
    "interstellar",
    "fight-club"
  ]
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
	result, err := c.Run(ctx, "letterboxd/ratings-bulk", sandbase.Params{
		"films": []any{"interstellar", "fight-club"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/letterboxd/ratings-bulk` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `films` | array | yes | Film slugs, Letterboxd film URLs or boxd.it links, in any mix.  |

## Details

This API retrieves current weighted average ratings and total rating counts for batches of up to 50 films in a single request. It takes an array containing any combination of film slugs, canonical Letterboxd URLs, or boxd.it short links. The response provides a dedicated result row for every submitted item with its resolved identifiers and metrics or an error code.

### Use cases

- Enriching movie catalog databases with current community scores and total vote counts.
- Updating rating displays and sorting metrics across multiple films in batch pipelines.
- Resolving mixed lists of boxd.it links and film URLs into canonical slugs and internal identifiers.
- Cross-referencing Letterboxd audience scores alongside ratings from other review platforms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/letterboxd/ratings-bulk" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"films": ["interstellar", "fight-club"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `films` | array<string> | Yes | Film slugs, Letterboxd film URLs or boxd.it links, in any mix. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "failed": 0,
  "items": [
    {
      "error": null,
      "input": "interstellar",
      "lid": "4VZ8",
      "rating_count": 6901063,
      "slug": "interstellar",
      "url": "https://letterboxd.com/film/interstellar/",
      "weighted_average": 4.46
    }
  ],
  "observed_at_ms": 1798478117355,
  "succeeded": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `failed` | Number of input items that encountered errors or could not be found. |
| `succeeded` | Number of input items successfully resolved and retrieved. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data was captured. |
| `items[].input` | Original string value supplied in the request films array. |
| `items[].lid` | Letterboxd internal short alphanumeric film identifier. |
| `items[].slug` | Canonical Letterboxd URL slug for the film. |
| `items[].url` | Canonical full URL pointing to the film page. |
| `items[].weighted_average` | Current weighted average rating on a scale from 0.5 to 5.0. |
| `items[].rating_count` | Total count of user ratings recorded for the film. |
| `items[].error` | Error code if retrieval failed for this specific item, or null on success. |

### Notes

- Accepts up to 50 film items per call, which can be provided as slugs, full canonical URLs, or boxd.it redirect links.
- Individual failures (such as 'not_found' for invalid slugs) populate `items[].error` without causing the rest of the batch to fail.
- To access complete film metadata like cast, crew, and synopsis, use [letterboxd/film](film.md), or query [letterboxd/film-ratings](film-ratings.md) for full rating breakdown histograms.
- Data comes from Letterboxd and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/letterboxd/ratings-bulk.json`](../../../catalog/models/letterboxd/ratings-bulk.json) · Store page: https://www.sandbase.ai/model/letterboxd/ratings-bulk
