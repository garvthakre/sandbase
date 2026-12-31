# iNaturalist Taxon Details API: pricing, parameters and code examples

`inaturalist/get-taxon` · data API · iNaturalist · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/inaturalist.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=inaturalist%2Fget-taxon#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Fetch full taxonomy and conservation metadata once you have an iNaturalist taxon id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=inaturalist%2Fget-taxon#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=inaturalist%2Fget-taxon#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "inaturalist/get-taxon", "id": 48662}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('inaturalist/get-taxon', {'id': 48662})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("inaturalist/get-taxon", {
  "id": 48662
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
	result, err := c.Run(ctx, "inaturalist/get-taxon", sandbase.Params{
		"id": 48662,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/inaturalist/get-taxon` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number | yes | Numeric iNaturalist taxon id, e.g. 48662 (Monarch butterfly).  |

## Details

This API returns detailed taxonomic metadata, conservation details, and media links for a specific biological taxon. It requires a single numeric iNaturalist taxon ID as input. Responses include scientific and common names, taxonomic hierarchy, conservation status, and global observation counts.

### Use cases

- Displaying species profile pages with verified common names, scientific classifications, and default photos.
- Checking the conservation status and assessing authority for threatened or protected wildlife.
- Traversing taxonomic lineages by extracting higher-level ancestor taxon IDs.
- Determining global observation volume and linking out to related Wikipedia articles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/inaturalist/get-taxon" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 48662}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | Yes | Numeric iNaturalist taxon id, e.g. 48662 (Monarch butterfly). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "ancestor_ids": [
    48460
  ],
  "conservation_status": {
    "authority": "NatureServe",
    "status": "G4",
    "status_name": null
  },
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
  "wikipedia_url": "https://en.wikipedia.org/wiki/Danaus plexippus"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier for the taxon in iNaturalist. |
| `name` | Formal scientific name of the taxon. |
| `preferred_common_name` | Primary common name for the taxon, when available. |
| `rank` | Taxonomic rank of the organism, such as species, genus, or family. |
| `ancestor_ids[]` | List of numeric taxon IDs representing the organism's higher-level taxonomic hierarchy. |
| `conservation_status.authority` | Name of the agency or organization that assessed the conservation status, such as NatureServe. |
| `conservation_status.status` | Conservation rating code assigned by the authority, such as G4. |
| `observations_count` | Total count of recorded observations for this taxon across iNaturalist. |
| `default_photo_url` | Direct URL to the primary representative photograph of the taxon. |
| `wikipedia_url` | Direct URL to the taxon's entry on Wikipedia. |

### Notes

- The request accepts a single numeric integer for the `id` parameter.
- If you only have a common or scientific name, find the taxon ID first using [inaturalist/search-taxa](search-taxa.md).
- You can use the resulting taxon ID to filter records in [inaturalist/search-observations](search-observations.md).
- Nested properties like `conservation_status.status_name` may return null if not provided by the cataloging authority.
- Data comes from iNaturalist and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/inaturalist/get-taxon.json`](../../../catalog/models/inaturalist/get-taxon.json) · Store page: https://www.sandbase.ai/model/inaturalist/get-taxon
