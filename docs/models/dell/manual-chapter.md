# Dell Manual Chapter API: pricing, parameters and code examples

`dell/manual-chapter` · data API · Dell · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dell.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dell%2Fmanual-chapter#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After support_documents gave you a book_id and a guid, read a chapter; use the returned toc to find the guid of 'Keyboard', 'External ports and slots', 'Power adapter' or any other specification chapter.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dell%2Fmanual-chapter#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dell%2Fmanual-chapter#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dell/manual-chapter", "book_id": "dellpro16plus_pb-16250_om", "guid": "guid-f4d96b7c-8a4a-4f24-8b88-1f81d17905bb", "product_code": "dell-pro-pb16250-laptop"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dell/manual-chapter', {'book_id': 'dellpro16plus_pb-16250_om', 'guid': 'guid-f4d96b7c-8a4a-4f24-8b88-1f81d17905bb', 'product_code': 'dell-pro-pb16250-laptop'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dell/manual-chapter", {
  "book_id": "dellpro16plus_pb-16250_om",
  "guid": "guid-f4d96b7c-8a4a-4f24-8b88-1f81d17905bb",
  "product_code": "dell-pro-pb16250-laptop"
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
	result, err := c.Run(ctx, "dell/manual-chapter", sandbase.Params{
		"book_id": "dellpro16plus_pb-16250_om",
		"guid": "guid-f4d96b7c-8a4a-4f24-8b88-1f81d17905bb",
		"product_code": "dell-pro-pb16250-laptop",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dell/manual-chapter` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `guid` | string | yes | Chapter guid, e.g. guid-f4d96b7c-8a4a-4f24-8b88-1f81d17905bb. Pattern: ^guid-[0-9a-fA-F-]{8,60}$.  |
| `topic` | string |  | Optional chapter slug for the URL path; Dell resolves the chapter by guid, so any slug works. Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{0,159}$.  |
| `locale` | string |  | Manual language/locale (Dell posts manuals in 30+ languages). Pattern: ^[a-z]{2}-[a-z]{2}$.  |
| `book_id` | string | yes | Manual book id, e.g. dellpro16plus_pb-16250_om. Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]{1,119}$.  |
| `product_code` | string | yes | Support product code, e.g. dell-pro-pb16250-laptop. Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{1,119}$.  |
| `toc_max_depth` | number |  | Deepest table-of-contents level to return: 0 = top-level chapters only, 1 (default) = chapters and their sections (the specification sections such as Keyboard or External ports and slots live at depth 1).  |

## Details

This API retrieves the full content of an individual chapter or topic from an HTML-based Dell product manual. It requires a manual book identifier, a product code, and a chapter GUID, which can be obtained via [dell/support-documents](support-documents.md). Responses include text paragraphs, structured specification tables, advisory notes, and the manual's table of contents.

### Use cases

- Extract hardware specification tables for components such as keyboards, displays, or power adapters.
- Retrieve official advisory notes and warnings associated with specific device maintenance topics.
- Traverse a product manual's structure by using the returned table of contents and chapter GUIDs.
- Fetch translated documentation content by requesting different regional language locales.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dell/manual-chapter" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"book_id": "dellpro16plus_pb-16250_om", "guid": "guid-f4d96b7c-8a4a-4f24-8b88-1f81d17905bb", "product_code": "dell-pro-pb16250-laptop"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `book_id` | string | Yes | Manual book id, e.g. dellpro16plus_pb-16250_om. Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]{1,119}$. |
| `guid` | string | Yes | Chapter guid, e.g. guid-f4d96b7c-8a4a-4f24-8b88-1f81d17905bb. Pattern: ^guid-[0-9a-fA-F-]{8,60}$. |
| `locale` | string | No | Manual language/locale (Dell posts manuals in 30+ languages). Pattern: ^[a-z]{2}-[a-z]{2}$. |
| `product_code` | string | Yes | Support product code, e.g. dell-pro-pb16250-laptop. Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{1,119}$. |
| `toc_max_depth` | number | No | Deepest table-of-contents level to return: 0 = top-level chapters only, 1 (default) = chapters and their sections (the specification sections such as Keyboard or External ports and slots live at depth 1). |
| `topic` | string | No | Optional chapter slug for the URL path; Dell resolves the chapter by guid, so any slug works. Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{0,159}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "book_id": "dellpro16plus_pb-16250_om",
  "book_title": "Dell Pro 16 Plus PB16250 (Intel Core Ultra 200V Series) Owner's Manual",
  "guid": "guid-f4d96b7c-8a4a-4f24-8b88-1f81d17905bb",
  "locale": "en-us",
  "notes": [
    "NOTE:You can define the primary behavior of the function keys (F1–F12) by changing Function Key Behavior in the BIOS Setup program."
  ],
  "observed_at_ms": 1798474360402,
  "paragraphs": [
    "The following table lists the keyboard specifications of your Dell Pro 16 Plus."
  ],
  "product_code": "dell-pro-pb16250-laptop",
  "tables": [
    {
      "caption": "Table 1. Keyboard specifications",
      "headers": [
        "Description"
      ],
      "rows": [
        [
          "Keyboard type"
        ]
      ]
    }
  ],
  "title": "Keyboard",
  "toc": [
    {
      "depth": 0,
      "guid": "guid-5b8de7b7-879f-45a4-88e0-732155904029",
      "slug": "notes-cautions-and-warnings",
      "title": "Notes, cautions, and warnings"
    }
  ],
  "toc_count": 97,
  "toc_max_depth": 1,
  "toc_total": 177,
  "url": "https://www.dell.com/support/manuals/en-us/dell-pro-pb16250-laptop/dellpro16plus_pb-16250_om/topic?guid=guid-f4d96b7c-8a4a-4f24-8b88-1f81d17905bb&lang=en-us"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `book_title` | The full title of the manual as published by Dell. |
| `title` | The title of the requested chapter or topic. |
| `paragraphs[]` | An array of text paragraphs contained within the chapter. |
| `notes[]` | An array of highlighted notes, warnings, or operational tips from the chapter. |
| `tables[].caption` | The descriptive title or caption identifying a specification table. |
| `tables[].headers[]` | An array of column header names for a specification table. |
| `toc[].guid` | The unique identifier for a table of contents entry, used to query that specific chapter. |
| `toc[].depth` | The hierarchy level of the chapter in the table of contents, where 0 is top-level. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the chapter data was retrieved. |

### Notes

- Use [dell/support-documents](support-documents.md) to discover valid `book_id` and chapter `guid` values for a given `product_code`.
- The `guid` parameter must adhere to the `^guid-[0-9a-fA-F-]{8,60}$` format; invalid or missing chapter GUIDs will result in a not_found error.
- The `toc_max_depth` parameter defaults to 1, returning top-level chapters (0) and secondary sections (1); set to 0 to only receive top-level chapters.
- Data comes from Dell and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dell/manual-chapter.json`](../../../catalog/models/dell/manual-chapter.json) · Store page: https://www.sandbase.ai/model/dell/manual-chapter
