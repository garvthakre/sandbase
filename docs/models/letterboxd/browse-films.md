# Letterboxd Film Discovery API: pricing, parameters and code examples

`letterboxd/browse-films` · data API · Letterboxd · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/letterboxd.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=letterboxd%2Fbrowse-films#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover films and collect many average ratings without a fixed URL list.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=letterboxd%2Fbrowse-films#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=letterboxd%2Fbrowse-films#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "letterboxd/browse-films"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('letterboxd/browse-films', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("letterboxd/browse-films", {});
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
	result, err := c.Run(ctx, "letterboxd/browse-films", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/letterboxd/browse-films` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of 72 films.  |

## Details

This API retrieves Letterboxd's all-time most popular films in batches of 72 titles per page. Each entry includes identifiers, release year, page URL, and the average user rating displayed on the site's poster. The only required or optional input parameter is a 1-based page number.

### Use cases

- Seed a local database with popular films and their canonical Letterboxd identifiers.
- Discover and crawl top-ranked movies without needing a predefined list of URLs.
- Collect baseline average ratings across Letterboxd's most logged films.
- Map internal film registries to Letterboxd URLs and slugs in bulk.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/letterboxd/browse-films" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page of 72 films. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "films": [
    {
      "average_rating": 4.04,
      "film_id": "1234472",
      "lid": "PNqo",
      "name": "Obsession",
      "slug": "obsession-2025",
      "url": "https://letterboxd.com/film/obsession-2025/",
      "year": 2025
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798475518261,
  "page": 1,
  "sort": "popular",
  "total_films": 1295789
}
```

### Response fields

| Field | Meaning |
|---|---|
| `films[].average_rating` | The average rating out of 5 stars attached to the poster, or null if not yet rated. |
| `films[].film_id` | The internal numeric identifier for the film as a string. |
| `films[].lid` | The short alphanumeric identifier for the film. |
| `films[].name` | The primary release title of the film. |
| `films[].slug` | The URL-safe slug used in Letterboxd paths. |
| `films[].url` | The canonical web URL for the film's Letterboxd page. |
| `films[].year` | The four-digit release year of the film. |
| `next_page` | The integer number for the subsequent page of results. |
| `total_films` | The total count of films available across the entire popular browsing index. |

### Notes

- Results are paginated at 72 films per call; pass the returned `next_page` value into `page` to continue sequentially.
- The sort order is fixed to all-time popularity (`popular`) and cannot be changed via parameters.
- To retrieve full metadata, cast, or full rating distributions for an item, pass its identifier to [letterboxd/film](film.md) or [letterboxd/film-ratings](film-ratings.md).
- Data comes from Letterboxd and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/letterboxd/browse-films.json`](../../../catalog/models/letterboxd/browse-films.json) · Store page: https://www.sandbase.ai/model/letterboxd/browse-films
