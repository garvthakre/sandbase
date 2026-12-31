# TMDB Cast and Crew API: pricing, parameters and code examples

`tmdb/get-credits` · data API · TMDB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tmdb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tmdb%2Fget-credits#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who is in a film or show and who made it, beyond the top-billed strip get_title returns.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tmdb%2Fget-credits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tmdb%2Fget-credits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tmdb/get-credits", "media_type": "movie", "tmdb_id": 27205}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tmdb/get-credits', {'media_type': 'movie', 'tmdb_id': 27205})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tmdb/get-credits", {
  "media_type": "movie",
  "tmdb_id": 27205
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
	result, err := c.Run(ctx, "tmdb/get-credits", sandbase.Params{
		"media_type": "movie",
		"tmdb_id": 27205,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tmdb/get-credits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A themoviedb.org movie or TV URL; alternative to media_type + tmdb_id.  |
| `tmdb_id` | number |  | Tmdb id.  |
| `media_type` | string |  | Media type.  |

## Details

The TMDB Get Credits API returns the complete cast and crew listings for a movie or TV show, including character names, billing order, departments, and specific production jobs. It requires either a valid `media_type` alongside a numeric `tmdb_id`, or a direct TMDB media page `url`. This endpoint provides the full personnel list rather than only top-billed entries.

### Use cases

- Displaying the complete cast list with character roles and billing order on a media details page.
- Cataloging production crew members filtered by department such as Art, Sound, or Directing.
- Collecting unique person identifiers to look up individual biographies using the tmdb/get-person endpoint.
- Calculating total production personnel scale using the aggregated cast and crew counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tmdb/get-credits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"media_type": "movie", "tmdb_id": 27205}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `media_type` | string | No | Media type. |
| `tmdb_id` | number | No | Tmdb id. |
| `url` | string | No | A themoviedb.org movie or TV URL; alternative to media_type + tmdb_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cast": [
    {
      "character": "Dom Cobb",
      "name": "Leonardo DiCaprio",
      "order": 0,
      "person_id": 6193,
      "url": "https://www.themoviedb.org/person/6193-leonardo-dicaprio"
    }
  ],
  "cast_count": 52,
  "crew": [
    {
      "department": "Art 70",
      "jobs": [
        "Art Department Assistant"
      ],
      "name": "Clinton Wade Childress",
      "person_id": 2157621,
      "url": "https://www.themoviedb.org/person/2157621-clinton-wade-childress"
    }
  ],
  "crew_count": 731,
  "media_type": "movie",
  "observed_at_ms": 1797263132176,
  "title": "Inception",
  "tmdb_id": 27205,
  "url": "https://www.themoviedb.org/movie/27205-inception/cast",
  "year": 2010
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cast[].name` | Full name of the credited cast member. |
| `cast[].character` | Character or role portrayed by the cast member in the title. |
| `cast[].order` | Billing rank of the actor, formatted as a zero-based integer index. |
| `cast[].person_id` | Unique TMDB integer identifier for the cast member. |
| `cast_count` | Total number of credited cast members recorded for the title. |
| `crew[].department` | Production department name associated with the crew role. |
| `crew[].jobs[]` | Array of specific job titles assigned to the crew member within the department. |
| `crew_count` | Total number of credited crew members recorded for the title. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds recorded at the time of data retrieval. |
| `year` | Four-digit release year of the movie or television show. |

### Notes

- Requests require either a full themoviedb.org URL in `url` or both `media_type` ('movie' or 'tv') and `tmdb_id`.
- To retrieve high-level title overview details without full personnel lists, use [tmdb/get-title](get-title.md).
- Individual cast and crew profiles can be looked up using their `person_id` via [tmdb/get-person](get-person.md).
- Data comes from TMDB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tmdb/get-credits.json`](../../../catalog/models/tmdb/get-credits.json) · Store page: https://www.sandbase.ai/model/tmdb/get-credits
