# iNaturalist Search Observations API: pricing, parameters and code examples

`inaturalist/search-observations` · data API · iNaturalist · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/inaturalist.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=inaturalist%2Fsearch-observations#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Retrieve real-world sightings and geo-located records for a species or search term.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=inaturalist%2Fsearch-observations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=inaturalist%2Fsearch-observations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "inaturalist/search-observations", "taxon_id": 48662}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('inaturalist/search-observations', {'taxon_id': 48662})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("inaturalist/search-observations", {
  "taxon_id": 48662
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
	result, err := c.Run(ctx, "inaturalist/search-observations", sandbase.Params{
		"taxon_id": 48662,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/inaturalist/search-observations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Free-text query across observation species guesses, descriptions, and tags.  |
| `page` | number |  | 1-based page number (default 1).  |
| `order` | string |  | Sort direction (default desc).  |
| `order_by` | string |  | Sort field (default created_at).  |
| `per_page` | number |  | Results per page (default 10, max 30).  |
| `taxon_id` | number |  | Numeric iNaturalist taxon id to filter by.  |
| `quality_grade` | string |  | Observation verification grade.  |

## Details

This API returns wildlife observation records from iNaturalist, including sighting dates, geographic coordinates, photos, and taxonomic classifications. Queries can be filtered using a taxon ID, free-text search terms, or quality verification status. Results support sorting by fields like observation date and standard page-based pagination.

### Use cases

- Map recent geographic sightings of a specific species using recorded GPS coordinates.
- Export research-grade observation data for ecological modeling and species distribution studies.
- Retrieve reference photographs and community identification counts for biodiversity verification.
- Track sightings submitted by specific search terms across observation descriptions and tags.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/inaturalist/search-observations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"taxon_id": 48662}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `order` | string | No | Sort direction (default desc). |
| `order_by` | string | No | Sort field (default created_at). |
| `page` | number | No | 1-based page number (default 1). |
| `per_page` | number | No | Results per page (default 10, max 30). |
| `q` | string | No | Free-text query across observation species guesses, descriptions, and tags. |
| `quality_grade` | string | No | Observation verification grade. |
| `taxon_id` | number | No | Numeric iNaturalist taxon id to filter by. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "page": 1,
  "per_page": 10,
  "results": [
    {
      "faves_count": 0,
      "id": 422230834,
      "license_code": "cc-by-nc",
      "location": "40.0542988494,-83.2026084382",
      "num_identification_agreements": 1,
      "observed_on": "2026-12-24",
      "observer_login": "bluej_farm",
      "photo_url": "https://inaturalist-open-data.s3.amazonaws.com/photos/778693432/square.jpg",
      "place_guess": "Elliott Rd, Hilliard, OH, US",
      "quality_grade": "needs_id",
      "species_guess": "Monarch",
      "taxon_common_name": "Monarch",
      "taxon_id": 48662,
      "taxon_name": "Danaus plexippus",
      "url": "https://www.inaturalist.org/observations/422230834",
      "uuid": "3773b662-85f0-44f2-af41-0f168db30d72"
    }
  ],
  "total_results": 576718
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_results` | Total number of observations matching the search criteria across all pages. |
| `results[].id` | Unique numeric identifier for the observation. |
| `results[].observed_on` | Date the sighting took place, formatted as YYYY-MM-DD. |
| `results[].location` | Latitude and longitude coordinates of the observation as a comma-separated string. |
| `results[].quality_grade` | Verification status of the observation, such as 'research' or 'needs_id'. |
| `results[].num_identification_agreements` | Number of community identifications agreeing with the assigned taxon. |
| `results[].taxon_name` | Scientific name of the observed taxon. |
| `results[].taxon_common_name` | Common name assigned to the observed taxon. |
| `results[].photo_url` | Direct URL to a square thumbnail image uploaded with the observation. |

### Notes

- Pagination uses 1-based indexing via `page`, with a maximum limit of 30 items per request set by `per_page`.
- Geographic coordinates in `location` are returned as a single string formatted as latitude followed by longitude.
- To look up valid numeric identifiers for the `taxon_id` filter, use [inaturalist/search-taxa](search-taxa.md) or [inaturalist/get-taxon](get-taxon.md).
- Data comes from iNaturalist and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/inaturalist/search-observations.json`](../../../catalog/models/inaturalist/search-observations.json) · Store page: https://www.sandbase.ai/model/inaturalist/search-observations
