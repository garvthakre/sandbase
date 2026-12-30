# Printables Search Models API: pricing, parameters and code examples

`printables/search-models` · data API · Printables · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/printables.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=printables%2Fsearch-models#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here when you have a topic or keyword (for example ashtray, Prusa MINI spool holder).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=printables%2Fsearch-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=printables%2Fsearch-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "printables/search-models", "query": "ashtray"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('printables/search-models', {'query': 'ashtray'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("printables/search-models", {
  "query": "ashtray"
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
	result, err := c.Run(ctx, "printables/search-models", sandbase.Params{
		"query": "ashtray",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/printables/search-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Page size (1-50). The site throttles oversized requests, so larger pages are refused.  |
| `query` | string | yes | Search text; must contain a non-whitespace character.  |
| `offset` | number |  | Number of hits to skip; use next_offset from the previous page.  |

## Details

Executes a full-text search across Printables 3D models and returns matching items ordered by best match. It requires a text query and accepts pagination parameters to control the offset and page size. Results include model metadata, creator profiles, download metrics, cover images, and the total match count.

### Use cases

- Find models matching a specific object keyword like 'ashtray' or printer accessory.
- Retrieve unique model IDs to feed into detail endpoints like [printables/get-model](get-model.md).
- Display a paginated gallery of 3D print cards with cover photos and creator handles.
- Sort and filter search results locally by likes, makes, or average ratings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/printables/search-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "ashtray"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Page size (1-50). The site throttles oversized requests, so larger pages are refused. |
| `offset` | number | No | Number of hits to skip; use next_offset from the previous page. |
| `query` | string | Yes | Search text; must contain a non-whitespace character. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "limit": 20,
  "models": [
    {
      "category": {
        "id": "44",
        "name": "Home Decor"
      },
      "comment_count": 28,
      "date_published": "2023-11-30T00:49:48.387153+00:00",
      "download_count": 3213,
      "files_count": 4,
      "first_published": "2021-03-15T21:31:33.922319+00:00",
      "has_model": true,
      "id": "60046",
      "image": {
        "height": 2013,
        "url": "https://media.printables.com/media/prints/60046/images/629848_8b10dee2-fca9-4417-b604-02691662b997/dsc01993.jpg",
        "width": 3020
      },
      "likes_count": 197,
      "maker": {
        "avatar_url": "https://media.printables.com/media/auth/avatars/7f/7f879268-c43b-47cb-b763-8a73206f9d3a.jpg",
        "handle": "majkjanu_62112",
        "id": "62112",
        "url": "https://www.printables.com/@majkjanu_62112",
        "username": "majkjanu"
      },
      "makes_count": 18,
      "name": "IQOS HEETS ashtray",
      "nsfw": false,
      "premium": false,
      "price": null,
      "rating_avg": 4.8235294118,
      "rating_count": 17,
      "slug": "iqos-heets-ashtray",
      "summary": "Ashtray for heated cigarettes. 100×120mm",
      "url": "https://www.printables.com/model/60046-iqos-heets-ashtray"
    }
  ],
  "next_offset": 20,
  "observed_at_ms": 1798474070949,
  "offset": 0,
  "ordering": "best_match",
  "query": "ashtray",
  "total_count": 584
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of models on Printables matching the search query. |
| `next_offset` | The offset value to pass into the next request to fetch the subsequent page of results. |
| `models[].id` | Unique string identifier for the model, used in model-specific endpoints. |
| `models[].name` | The public title of the 3D model. |
| `models[].category.name` | The display name of the primary category assigned to the model. |
| `models[].download_count` | Total count of file downloads recorded for this model. |
| `models[].rating_avg` | Average user rating score, on a scale up to 5.0. |
| `models[].maker.handle` | The unique username handle of the user who published the model. |
| `models[].image.url` | Full HTTPS URL to the model's primary preview or cover image. |
| `models[].date_published` | ISO 8601 timestamp with UTC offset indicating when the current model version was published. |

### Notes

- The query parameter must contain at least one non-whitespace character.
- Pagination is controlled using limit (maximum 50) and offset; pass next_offset from the response into offset for subsequent pages.
- Use the returned models[].id with [printables/get-model](get-model.md) or [printables/get-download-link](get-download-link.md) to access complete model details and file assets.
- Data comes from Printables and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/printables/search-models.json`](../../../catalog/models/printables/search-models.json) · Store page: https://www.sandbase.ai/model/printables/search-models
