# NIH 3D Model Search API: pricing, parameters and code examples

`threed-nih/search` · data API · NIH 3D · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nih-3d.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=threed-nih%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find 3D models of an organ, molecule, pathogen or device, or list a collection or licence, then call get_entry for files, formats, polygon counts and download links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=threed-nih%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=threed-nih%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "threed-nih/search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('threed-nih/search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("threed-nih/search", {});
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
	result, err := c.Run(ctx, "threed-nih/search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/threed-nih/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; pass the previous next_page.  |
| `sort` | string |  | relevance needs a query and falls back to newest (highest id first) without one.  |
| `limit` | number |  | Limit.  |
| `query` | string |  | Free text, all words required (letters and digits; punctuation is ignored), e.g. 'heart valve', 'hemoglobin'. A 3DPX id such as 3DPX-021281 looks that entry up.  |
| `author` | string |  | Exact submitter display name, as returned in author.  |
| `license` | string |  | Exact licence label, e.g. CC-BY, Public Domain, CC-BY-NC, CC-BY-SA, CC-BY-NC-SA, CC-BY-NC-ND, GNU GPLv3, BSD-2.  |
| `category` | string |  | Category.  |
| `collection` | string |  | Collection slug from list_collections, e.g. hra, heart-library, 3d-pollen-library, covid-19-response; or its numeric id.  |
| `human_data` | boolean |  | true: only models whose organism is Homo sapiens; false: exclude them.  |

## Details

The NIH 3D Search API searches published 3D models across molecules, organisms, anatomical structures, and laboratory hardware. It accepts optional, combined search filters including text queries, category names, licenses, submitters, collection slugs, and human origin flags. Results return item metadata, counts, and aggregated facets for category, keyword, and license distributions.

### Use cases

- Locate 3D models of specific biomolecules, pathogens, or organs using free-text keywords.
- Filter models permitted for commercial use under licenses such as CC-BY or Public Domain.
- Retrieve all models contributed by a specific author or curated under a specific collection.
- Find 3D-printable or mesh-ready files derived exclusively from human biological data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/threed-nih/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `author` | string | No | Exact submitter display name, as returned in author. |
| `category` | string | No | Category. |
| `collection` | string | No | Collection slug from list_collections, e.g. hra, heart-library, 3d-pollen-library, covid-19-response; or its numeric id. |
| `human_data` | boolean | No | true: only models whose organism is Homo sapiens; false: exclude them. |
| `license` | string | No | Exact licence label, e.g. CC-BY, Public Domain, CC-BY-NC, CC-BY-SA, CC-BY-NC-SA, CC-BY-NC-ND, GNU GPLv3, BSD-2. |
| `limit` | number | No | Limit. |
| `page` | number | No | 1-based page; pass the previous next_page. |
| `query` | string | No | Free text, all words required (letters and digits; punctuation is ignored), e.g. 'heart valve', 'hemoglobin'. A 3DPX id such as 3DPX-021281 looks that entry up. |
| `sort` | string | No | relevance needs a query and falls back to newest (highest id first) without one. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "facets": {
    "category": [
      {
        "count": 8589,
        "value": "Biomacromolecules"
      }
    ],
    "keywords": [
      {
        "count": 425,
        "value": "HYDROLASE"
      }
    ],
    "license": [
      {
        "count": 9246,
        "value": "CC-BY"
      }
    ]
  },
  "limit": 10,
  "next_page": 2,
  "observed_at_ms": 1798475678387,
  "page": 1,
  "query": "type:entry AND submissionstatus:\"Published\"?start=0&size=10&sort=sorted_id desc",
  "results": [
    {
      "author": "MolGod",
      "category": "Small Molecules",
      "collections": [],
      "created": "2026-12-28T01:59:48.202Z",
      "description": "This entry presents 2-Ethylhexanoic Acid (C8H16O2; CAS 149-57-5; PubChem CID 8697 ) as a 3D-printable ball-and-stick model in which every atom carries its en...",
      "download_count": 1,
      "has_mesh": true,
      "id": "3DPX-024223",
      "keywords": [
        "3D Printing"
      ],
      "license": {
        "attribution_required": true,
        "commercial_use": true,
        "name": "CC-BY-SA",
        "url": "https://creativecommons.org/licenses/by-sa/4.0/"
      },
      "optimized_for_3d_printing": false,
      "published": "2026-12-28T02:04:16.841Z",
      "tags": [],
      "taxonomy": null,
      "thumbnail_url": "https://3d.nih.gov/api/submissions/46442/runs/36b73dee-6640-4309-a648-da242c5349d7/output-files/2509340",
      "title": "2-Ethylhexanoic Acid - engraved ball-and-stick model (CAS 149-57-5)",
      "url": "https://3d.nih.gov/entries/3DPX-024223",
      "view_count": 2
    }
  ],
  "total_count": 16069
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].id` | The unique 3DPX identifier for the model entry, such as '3DPX-024223'. |
| `results[].title` | The display title of the 3D model. |
| `results[].category` | The primary classification category of the model, such as 'Small Molecules' or 'Biomacromolecules'. |
| `results[].license.name` | The standard license name applied to the entry, such as 'CC-BY-SA' or 'Public Domain'. |
| `results[].license.commercial_use` | Boolean flag indicating whether commercial use of the 3D asset is permitted. |
| `results[].has_mesh` | Boolean flag indicating whether a 3D polygonal mesh is available for this entry. |
| `results[].thumbnail_url` | Direct URL to a rendered image preview of the model. |
| `facets.category[]` | Aggregated counts of matching entries grouped by category value across the entire result set. |
| `next_page` | The 1-based index to pass to the page parameter to retrieve the next set of results, or null if on the last page. |
| `total_count` | The total number of published entries matching the provided search criteria. |

### Notes

- Pagination uses 1-based page numbers; supply the value from next_page to retrieve the subsequent page of entries.
- Valid collection slugs can be retrieved using [threed-nih/list-collections](list-collections.md).
- Pass a model's results[].id into [threed-nih/get-entry](get-entry.md) to retrieve downloadable file formats, polygon counts, and file URLs.
- Data comes from NIH 3D and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/threed-nih/search.json`](../../../catalog/models/threed-nih/search.json) · Store page: https://www.sandbase.ai/model/threed-nih/search
