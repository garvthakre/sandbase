# Vietnam Government Portal (Chinhphu.vn) List Legal Documents API: pricing, parameters and code examples

`chinhphu-vn/list-legal-documents` · data API · Vietnam Government Portal (Chinhphu.vn) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vietnam-government-portal-chinhphu-vn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=chinhphu-vn%2Flist-legal-documents#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

List Vietnamese legal normative documents, including decrees and decisions. Filter records newest first by keyword query, document code, and limit.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=chinhphu-vn%2Flist-legal-documents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=chinhphu-vn%2Flist-legal-documents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "chinhphu-vn/list-legal-documents"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('chinhphu-vn/list-legal-documents', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("chinhphu-vn/list-legal-documents", {});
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
	result, err := c.Run(ctx, "chinhphu-vn/list-legal-documents", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/chinhphu-vn/list-legal-documents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum legal documents to return (default 20, max 50). Without query these are the newest documents; with query, the newest matches.  |
| `query` | string |  | Optional keywords, searched with the site's own search over the full legal-document database (document number and abstract), newest first. The site matches the words as one phrase, ignoring case and Vietnamese…  |

## Details

This API retrieves Vietnamese legal normative documents—such as decrees, circulars, and decisions—from the official vanban.chinhphu.vn database sorted newest first. It accepts an optional search query to locate documents by keyword or document code across roughly 48,000 records. An optional limit parameter controls the number of documents returned.

### Use cases

- Tracking newly issued government decrees and circulars for regulatory compliance.
- Searching for sector-specific regulations, such as livestock or civil aviation rules, using keywords.
- Looking up a specific regulation directly using its formal document code.
- Feeding an automated compliance alert pipeline with recent legal publications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/chinhphu-vn/list-legal-documents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum legal documents to return (default 20, max 50). Without query these are the newest documents; with query, the newest matches. |
| `query` | string | No | Optional keywords, searched with the site's own search over the full legal-document database (document number and abstract), newest first. The site matches the words as one phrase, ignoring case and Vietnamese diacritics, so chan nuoi matches chăn nuôi; Nghị định 281 does not match 281/2026/NĐ-CP, so search a number as written in the code. An empty list means the database has no match. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "has_more": true,
  "items": [
    {
      "code": "457/2026/NĐ-CP",
      "docid": "220879",
      "issued_date": "25/12/2026",
      "summary": "Sửa đổi, bổ sung một số điều của Nghị định số 181/2024/NĐ-CP ngày 31 tháng 12 năm 2024 của Chính phủ quy định chi tiết một số điều của Luật Quản lý, sử dụng ...",
      "url": "https://vanban.chinhphu.vn/?pageid=27160&docid=220879&classid=1"
    }
  ],
  "query": null,
  "source_url": "https://vanban.chinhphu.vn/he-thong-van-ban?classid=1&mode=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of legal documents returned in the current response. |
| `has_more` | A boolean indicating whether additional matching documents exist beyond the current list. |
| `items[].code` | The official document code or identifier assigned by the issuing authority. |
| `items[].docid` | The internal system ID for the legal document on vanban.chinhphu.vn. |
| `items[].issued_date` | The official date the document was signed or issued, formatted as DD/MM/YYYY. |
| `items[].summary` | The title or abstract describing the scope and purpose of the legal document. |
| `items[].url` | The web address of the document entry on vanban.chinhphu.vn. |
| `query` | The keyword string applied to filter results, or null if listing the newest documents. |
| `source_url` | The portal URL corresponding to the listing or search request. |

### Notes

- The limit parameter accepts values from 1 to 50, defaulting to 20.
- Search queries match as a single phrase across document numbers and abstracts, ignoring letter case and Vietnamese diacritics (for example, 'chan nuoi' matches 'chăn nuôi').
- To view full document text and metadata using the docid field, call [chinhphu-vn/get-legal-document](get-legal-document.md).
- Data comes from Vietnam Government Portal (Chinhphu.vn) and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/chinhphu-vn/list-legal-documents.json`](../../../catalog/models/chinhphu-vn/list-legal-documents.json) · Store page: https://www.sandbase.ai/model/chinhphu-vn/list-legal-documents
