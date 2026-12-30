# USITC Harmonized Tariff Schedule Records List API: pricing, parameters and code examples

`hts-usitc/records-list` · data API · USITC Harmonized Tariff Schedule · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usitc-harmonized-tariff-schedule.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hts-usitc%2Frecords-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Full collection of the schedule: start with no cursor (chapter 01) or at a chapter, follow `next_cursor` until it is null.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hts-usitc%2Frecords-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hts-usitc%2Frecords-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hts-usitc/records-list"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hts-usitc/records-list', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hts-usitc/records-list", {});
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
	result, err := c.Run(ctx, "hts-usitc/records-list", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hts-usitc/records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows per page. Default 500; 5000 returns any chapter in one page (chapter 99, the largest, has about 3,350 rows).  |
| `chapter` | string |  | Chapter to start at, `01`..`99` (two digits). Default `01`. Not with `continuation`. Pattern: ^[0-9]{2}$.  |
| `continuation` | string |  | `next_cursor` from the previous page; pins the revision, chapter and row offset.  |

## Details

This API returns line items from the current revision of the United States Harmonized Tariff Schedule (HTS), segmented by two-digit chapters. Requests take an optional starting chapter, a page limit, and a continuation cursor to iterate sequentially through the schedule. It is intended for collecting and synchronizing the full tariff database.

### Use cases

- Ingesting the entire active Harmonized Tariff Schedule into a local customs database.
- Updating trade classification trees and duty rates in ERP or supply chain systems.
- Reconstructing tariff category hierarchies using indent levels and parent record identifiers.
- Extracting chapter-by-chapter tariff line data for trade policy compliance reviews.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hts-usitc/records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chapter` | string | No | Chapter to start at, `01`..`99` (two digits). Default `01`. Not with `continuation`. Pattern: ^[0-9]{2}$. |
| `continuation` | string | No | `next_cursor` from the previous page; pins the revision, chapter and row offset. |
| `limit` | number | No | Rows per page. Default 500; 5000 returns any chapter in one page (chapter 99, the largest, has about 3,350 rows). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chapter": "01",
  "next_cursor": "2026HTSRev24:02:0",
  "offset": 0,
  "publication_id": "2026HTSRev24",
  "records": [
    {
      "additional_duties": null,
      "chapter": "01",
      "description": "Live horses, asses, mules and hinnies:",
      "footnotes": [],
      "general": "",
      "hs6": null,
      "hts_level": 4,
      "htsno": "0101",
      "indent": 0,
      "other": "",
      "parent_htsno": null,
      "publication_id": "2026HTSRev24",
      "quota_quantity": null,
      "retrieved_at": "2026-12-28T16:18:50Z",
      "source_record_id": "0101",
      "source_url": "https://hts.usitc.gov/reststop/exportList?from=0100&to=0199&format=JSON&styles=false",
      "special": "",
      "statistical_suffix": null,
      "superior": false,
      "units": []
    }
  ],
  "retrieved_at": "2026-12-28T16:18:50Z",
  "segment_record_count": 126,
  "segment_url": "https://hts.usitc.gov/reststop/exportList?from=0100&to=0199&format=JSON&styles=false"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_id` | Identifier of the active HTS revision release, such as 2026HTSRev24. |
| `next_cursor` | Opaque cursor string encoding the revision, chapter, and offset for the next page, or null on the final page. |
| `records[].source_record_id` | Unique record identifier, matching the HTS number or formatted as chapter and ordinal for unnumbered headers. |
| `records[].htsno` | Formatted Harmonized Tariff Schedule code, or null for unnumbered intermediate headings. |
| `records[].description` | Official textual description of the commodity, heading, or tariff category. |
| `records[].indent` | Zero-based integer representing the hierarchical nesting depth of the item. |
| `records[].parent_htsno` | HTS code of the immediate parent heading, or null if the record is a top-level heading. |
| `records[].hs6` | Six-digit international Harmonized System code derived from the tariff line, or null if not applicable. |
| `records[].general` | General statutory rate of duty for imported goods from countries with normal trade relations. |

### Notes

- Paginate by passing the previous response's next_cursor into the continuation parameter; do not provide chapter when using continuation.
- If the USITC releases a new publication revision during an active crawl, continuation calls will fail with a publication_changed error rather than mixing revisions.
- Chapter 77 is reserved and skipped automatically along with any other empty chapters.
- To retrieve individual lines by identifier instead of walking entire chapters, use [hts-usitc/records-get](records-get.md).
- Data comes from USITC Harmonized Tariff Schedule and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hts-usitc/records-list.json`](../../../catalog/models/hts-usitc/records-list.json) · Store page: https://www.sandbase.ai/model/hts-usitc/records-list
