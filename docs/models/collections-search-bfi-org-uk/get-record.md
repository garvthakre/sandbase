# BFI Collections Search Record Details API: pricing, parameters and code examples

`collections-search-bfi-org-uk/get-record` · data API · BFI Collections Search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bfi-collections-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=collections-search-bfi-org-uk%2Fget-record#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read the full record behind a `search_records` row or a pasted /web/Details/{database}/{priref} URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=collections-search-bfi-org-uk%2Fget-record#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=collections-search-bfi-org-uk%2Fget-record#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "collections-search-bfi-org-uk/get-record", "priref": "https://collections-search.bfi.org.uk/web/Details/ChoiceFilmWorks/150019971"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('collections-search-bfi-org-uk/get-record', {'priref': 'https://collections-search.bfi.org.uk/web/Details/ChoiceFilmWorks/150019971'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("collections-search-bfi-org-uk/get-record", {
  "priref": "https://collections-search.bfi.org.uk/web/Details/ChoiceFilmWorks/150019971"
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
	result, err := c.Run(ctx, "collections-search-bfi-org-uk/get-record", sandbase.Params{
		"priref": "https://collections-search.bfi.org.uk/web/Details/ChoiceFilmWorks/150019971",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/collections-search-bfi-org-uk/get-record` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `priref` | string | yes | Numeric record identifier (150019971) or a pasted record URL (https://collections-search.bfi.org.uk/web/Details/ChoiceFilmWorks/150019971).  |
| `database` | string |  | Database of the record. Required unless `priref` is a full /web/Details/{database}/{priref} URL.  |

## Details

This API retrieves a single British Film Institute (BFI) Collections Search catalogue record, returning all label and value rows, links, and associated hierarchy records. It requires either a record's unique numeric priref along with its database name, or a direct record URL.

### Use cases

- Fetch detailed metadata, production dates, and external identifiers for a specific film work.
- List individual physical or digital holding items associated with a master film catalogue entry.
- Resolve linked entity prirefs for cast, crew, production companies, and related literature.
- Extract structured field values and references directly from a shared or saved BFI record URL.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/collections-search-bfi-org-uk/get-record" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"priref": "https://collections-search.bfi.org.uk/web/Details/ChoiceFilmWorks/150019971"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `database` | string | No | Database of the record. Required unless `priref` is a full /web/Details/{database}/{priref} URL. |
| `priref` | string | Yes | Numeric record identifier (150019971) or a pasted record URL (https://collections-search.bfi.org.uk/web/Details/ChoiceFilmWorks/150019971). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "database": "ChoiceFilmWorks",
  "fields": [
    {
      "label": "BFI identifier",
      "lines": [
        "24700"
      ],
      "links": [],
      "value": "24700"
    }
  ],
  "observed_at_ms": 1798477104280,
  "priref": "150019971",
  "related_records": [
    {
      "database": "ChoiceFilmItems",
      "description": "Item - C-1479009 - Video - Viewing | - Digital Audio Tape",
      "detail_url": "https://collections-search.bfi.org.uk/web/Details/ChoiceFilmItems/153847101",
      "priref": "153847101",
      "title": "BRIEF ENCOUNTER"
    }
  ],
  "source_url": "https://collections-search.bfi.org.uk/web/Details/ChoiceFilmWorks/150019971",
  "title": "Brief Encounter (Original)"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `database` | The name of the BFI collections database partition containing the record, such as ChoiceFilmWorks or ChoiceFilmItems. |
| `priref` | The primary reference identifier string uniquely identifying the record in the BFI collection. |
| `title` | The primary display title of the catalogue record. |
| `source_url` | The canonical web URL for the record on the BFI Collections Search portal. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the record data was collected. |
| `fields[]` | An array of all metadata attributes displayed on the record detail page. |
| `fields[].label` | The field attribute name, such as 'Title', 'Date', or 'BFI identifier'. |
| `fields[].lines[]` | An array of text strings corresponding to each line of text within the field value. |
| `fields[].value` | The full text content of the field, joined by newline characters if multi-line. |
| `related_records[]` | An array of hierarchical child or linked records, such as film items, copies, or holdings associated with the work. |

### Notes

- If you pass a complete `/web/Details/{database}/{priref}` URL into `priref`, the `database` parameter can be omitted.
- To discover available field names or look up entity references returned in `fields[].links`, use [collections-search-bfi-org-uk/list-search-fields](list-search-fields.md) or [collections-search-bfi-org-uk/lookup-terms](lookup-terms.md).
- Data comes from BFI Collections Search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/collections-search-bfi-org-uk/get-record.json`](../../../catalog/models/collections-search-bfi-org-uk/get-record.json) · Store page: https://www.sandbase.ai/model/collections-search-bfi-org-uk/get-record
