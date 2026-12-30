# ACL Anthology List Volume Papers API: pricing, parameters and code examples

`aclanthology/list-volume-papers` · data API · ACL Anthology · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/acl-anthology.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aclanthology%2Flist-volume-papers#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Browsing or filtering papers inside a specific conference proceedings volume without downloading the full archive.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aclanthology%2Flist-volume-papers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aclanthology%2Flist-volume-papers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aclanthology/list-volume-papers", "volume_id": "2024.acl-long"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aclanthology/list-volume-papers', {'volume_id': '2024.acl-long'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aclanthology/list-volume-papers", {
  "volume_id": "2024.acl-long"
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
	result, err := c.Run(ctx, "aclanthology/list-volume-papers", sandbase.Params{
		"volume_id": "2024.acl-long",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aclanthology/list-volume-papers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum papers to return (default 20, max 100).  |
| `query` | string |  | Optional case-insensitive filter on paper ID, title, or author name.  |
| `offset` | number |  | Zero-based item offset (default 0).  |
| `volume_id` | string | yes | ACL Anthology volume ID (e.g. P19-2, 2024.acl-long) or volume URL.  |
| `continuation` | string |  | Offset cursor from a previous page.  |

## Details

This API retrieves a paginated list of research papers published in a specific ACL Anthology proceedings volume. It requires a volume ID or volume URL, and supports optional filtering by keyword across paper titles, IDs, and authors.

### Use cases

- Retrieve all paper metadata and PDF links for a specific conference track or volume.
- Search for papers written by a specific author within a target conference proceedings.
- Collect BibTeX download URLs for papers in a volume to compile research bibliographies.
- Locate front matter, opening remarks, and appendices associated with an ACL proceedings volume.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aclanthology/list-volume-papers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"volume_id": "2024.acl-long"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Offset cursor from a previous page. |
| `limit` | number | No | Maximum papers to return (default 20, max 100). |
| `offset` | number | No | Zero-based item offset (default 0). |
| `query` | string | No | Optional case-insensitive filter on paper ID, title, or author name. |
| `volume_id` | string | Yes | ACL Anthology volume ID (e.g. P19-2, 2024.acl-long) or volume URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "20",
  "items": [
    {
      "authors": [],
      "bib_url": "https://aclanthology.org/2024.acl-long.0.bib",
      "paper_id": "2024.acl-long.0",
      "pdf_url": "https://aclanthology.org/2024.acl-long.0.pdf",
      "title": "Front Matter",
      "url": "https://aclanthology.org/2024.acl-long.0/",
      "xml_url": "https://aclanthology.org/2024.acl-long.0.xml"
    }
  ],
  "offset": 0,
  "source_url": "https://aclanthology.org/volumes/2024.acl-long/",
  "total_count": 865,
  "volume_id": "2024.acl-long",
  "volume_title": "Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `volume_id` | The unique identifier of the ACL Anthology proceedings volume. |
| `volume_title` | The full title of the proceedings volume. |
| `source_url` | The canonical web URL for the volume on the ACL Anthology website. |
| `total_count` | The total number of papers and documents available in the volume matching the criteria. |
| `continuation` | The pagination cursor string to pass in subsequent requests to retrieve the next page of results. |
| `items[].paper_id` | The unique identifier assigned to the individual paper. |
| `items[].title` | The title of the published paper or volume section. |
| `items[].authors[]` | The name of a contributing author for the paper, or empty for non-paper documents like front matter. |
| `items[].pdf_url` | The direct URL to download the full PDF text of the paper. |
| `items[].bib_url` | The direct URL to download the BibTeX citation for the paper. |

### Notes

- Pagination is handled using `offset` or `continuation` cursors, with `limit` defaulting to 20 and capped at 100 items per request.
- The `volume_id` parameter accepts standard anthology volume codes (such as '2024.acl-long' or 'P19-2') or direct volume URLs.
- Non-paper artifacts like front matter contain empty `authors` arrays.
- To discover volume identifiers before querying this endpoint, use [aclanthology/list-venue-volumes](list-venue-volumes.md), or inspect a single paper in detail using [aclanthology/get-paper](get-paper.md).
- Data comes from ACL Anthology and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aclanthology/list-volume-papers.json`](../../../catalog/models/aclanthology/list-volume-papers.json) · Store page: https://www.sandbase.ai/model/aclanthology/list-volume-papers
