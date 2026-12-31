# iNaturalist Taxa Search API: pricing, parameters and code examples

`inaturalist/search-taxa` · data API · iNaturalist · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/inaturalist.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=inaturalist%2Fsearch-taxa#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Find an iNaturalist taxon id by species or common name before calling get_taxon or search_observations.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=inaturalist%2Fsearch-taxa#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=inaturalist%2Fsearch-taxa#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "inaturalist/search-taxa", "q": "Danaus plexippus"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('inaturalist/search-taxa', {'q': 'Danaus plexippus'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("inaturalist/search-taxa", {
  "q": "Danaus plexippus"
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
	result, err := c.Run(ctx, "inaturalist/search-taxa", sandbase.Params{
		"q": "Danaus plexippus",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/inaturalist/search-taxa` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Scientific or common name query, e.g. Danaus plexippus or monarch.  |
| `page` | number |  | 1-based page number (default 1).  |
| `rank` | string |  | Optional taxonomic rank filter.  |
| `per_page` | number |  | Results per page (default 10, max 30).  |
| `is_active` | boolean |  | When true, restrict to active taxa; when false, inactive taxa.  |

## Details

This API searches iNaturalist taxa by common or scientific name and returns matching taxonomic records. It accepts a search query string alongside optional filters for taxonomic rank, active status, and pagination settings. Each result includes the taxon ID, scientific name, preferred common name, rank level, observation count, and media links.

### Use cases

- Look up an iNaturalist taxon ID by scientific name before fetching detailed metadata or observation records.
- Resolve common animal or plant names into standardized taxonomic classifications.
- Filter taxonomic search results by specific ranks such as species or kingdom.
- Retrieve representative photos and Wikipedia links for species search queries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/inaturalist/search-taxa" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "Danaus plexippus"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `is_active` | boolean | No | When true, restrict to active taxa; when false, inactive taxa. |
| `page` | number | No | 1-based page number (default 1). |
| `per_page` | number | No | Results per page (default 10, max 30). |
| `q` | string | Yes | Scientific or common name query, e.g. Danaus plexippus or monarch. |
| `rank` | string | No | Optional taxonomic rank filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 7,
  "page": 1,
  "per_page": 10,
  "query": "Danaus plexippus",
  "results": [
    {
      "default_photo_url": "https://inaturalist-open-data.s3.amazonaws.com/photos/227923335/medium.jpeg",
      "extinct": false,
      "iconic_taxon_name": "Insecta",
      "id": 48662,
      "is_active": true,
      "name": "Danaus plexippus",
      "observations_count": 576708,
      "preferred_common_name": "Monarch",
      "rank": "species",
      "rank_level": 10,
      "url": "https://www.inaturalist.org/taxa/48662",
      "wikipedia_url": "http://en.wikipedia.org/wiki/Monarch_butterfly"
    }
  ],
  "total_results": 7
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_results` | The total number of taxonomic records matching the search query across all pages. |
| `results[].id` | The unique integer identifier for the taxon in iNaturalist. |
| `results[].name` | The scientific name of the taxon as a string. |
| `results[].preferred_common_name` | The primary localized common name for the organism. |
| `results[].rank` | The taxonomic rank name, such as species or subspecies. |
| `results[].rank_level` | An integer representing the relative taxonomic level, where lower numbers indicate more specific ranks. |
| `results[].observations_count` | The total count of verified observations recorded for this taxon in iNaturalist. |
| `results[].default_photo_url` | Direct URL to a representative medium-sized photograph of the taxon. |
| `results[].wikipedia_url` | URL to the English Wikipedia article for the taxon, or null if unlinked. |

### Notes

- Pagination is controlled using 1-based page index parameters with a maximum of 30 results per page.
- Taxon IDs returned in `results[].id` can be used to retrieve full details via [inaturalist/get-taxon](get-taxon.md) or to filter records in [inaturalist/search-observations](search-observations.md).
- The `is_active` parameter allows restricting results to currently accepted taxa or including inactive, historical taxonomic names.
- Data comes from iNaturalist and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/inaturalist/search-taxa.json`](../../../catalog/models/inaturalist/search-taxa.json) · Store page: https://www.sandbase.ai/model/inaturalist/search-taxa
