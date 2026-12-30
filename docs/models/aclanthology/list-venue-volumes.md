# ACL Anthology List Venue Volumes API: pricing, parameters and code examples

`aclanthology/list-venue-volumes` · data API · ACL Anthology · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/acl-anthology.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aclanthology%2Flist-venue-volumes#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding volume IDs (such as 2024.acl-long, 2024.acl-short) for a given conference or journal.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aclanthology%2Flist-venue-volumes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aclanthology%2Flist-venue-volumes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aclanthology/list-venue-volumes", "venue": "acl"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aclanthology/list-venue-volumes', {'venue': 'acl'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aclanthology/list-venue-volumes", {
  "venue": "acl"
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
	result, err := c.Run(ctx, "aclanthology/list-venue-volumes", sandbase.Params{
		"venue": "acl",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aclanthology/list-venue-volumes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Optional publication year filter.  |
| `limit` | number |  | Maximum volumes to return (default 20, max 100).  |
| `venue` | string | yes | Venue slug (e.g. acl, emnlp, naacl) or venue URL.  |
| `offset` | number |  | Zero-based item offset (default 0).  |
| `continuation` | string |  | Offset cursor from a previous page.  |

## Details

This API lists publication proceedings volumes for a specific ACL Anthology venue, such as a conference or journal. It requires a venue identifier and supports optional filtering by publication year as well as offset-based pagination.

### Use cases

- Retrieving volume IDs like 2026.acl-long to look up individual conference proceedings.
- Listing all proceedings tracks published under a specific conference in a given year.
- Checking the total paper counts across different volumes of a venue.
- Collecting anthology URLs and volume metadata for archival or citation indexing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aclanthology/list-venue-volumes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"venue": "acl"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Offset cursor from a previous page. |
| `limit` | number | No | Maximum volumes to return (default 20, max 100). |
| `offset` | number | No | Zero-based item offset (default 0). |
| `venue` | string | Yes | Venue slug (e.g. acl, emnlp, naacl) or venue URL. |
| `year` | number | No | Optional publication year filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "20",
  "offset": 0,
  "source_url": "https://aclanthology.org/venues/acl/",
  "total_count": 136,
  "venue": "acl",
  "venue_title": "Annual Meeting of the Association for Computational Linguistics (ACL)",
  "volumes": [
    {
      "paper_count": 2223,
      "title": "Proceedings of the 64th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)",
      "url": "https://aclanthology.org/volumes/2026.acl-long/",
      "volume_id": "2026.acl-long",
      "year": 2026
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `venue` | The unique short slug for the requested venue, such as acl. |
| `venue_title` | The full descriptive name of the publication venue or conference. |
| `source_url` | The canonical web URL for the venue's page on the ACL Anthology website. |
| `total_count` | The total number of volumes available for this venue matching the query. |
| `continuation` | A string token or offset value passed into the continuation parameter to fetch the next page of results. |
| `volumes[].volume_id` | The unique identifier string for the volume, commonly formatted as year.venue-track. |
| `volumes[].title` | The complete publication title of the proceedings volume. |
| `volumes[].year` | The four-digit calendar year the volume was published. |
| `volumes[].paper_count` | The integer count of papers contained within the volume. |
| `volumes[].url` | The direct web URL to the volume's entry on the ACL Anthology. |

### Notes

- You can find valid venue slugs using [aclanthology/list-venues](list-venues.md).
- Once volume IDs are identified, use [aclanthology/list-volume-papers](list-volume-papers.md) to retrieve the papers published inside them.
- Results default to 20 volumes per page with a maximum limit of 100, and can be paged using offset or continuation.
- Data comes from ACL Anthology and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aclanthology/list-venue-volumes.json`](../../../catalog/models/aclanthology/list-venue-volumes.json) · Store page: https://www.sandbase.ai/model/aclanthology/list-venue-volumes
