# Harris County Clerk records search Get Foreclosure Notice API: pricing, parameters and code examples

`cclerk-hctx/get-foreclosure-notice` · data API · Harris County Clerk records search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/harris-county-clerk-records-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cclerk-hctx%2Fget-foreclosure-notice#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a foreclosure notice document id and need its dates and PDF link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cclerk-hctx%2Fget-foreclosure-notice#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cclerk-hctx%2Fget-foreclosure-notice#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cclerk-hctx/get-foreclosure-notice", "document_id": "FRCL-2025-4592"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cclerk-hctx/get-foreclosure-notice', {'document_id': 'FRCL-2025-4592'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cclerk-hctx/get-foreclosure-notice", {
  "document_id": "FRCL-2025-4592"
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
	result, err := c.Run(ctx, "cclerk-hctx/get-foreclosure-notice", sandbase.Params{
		"document_id": "FRCL-2025-4592",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cclerk-hctx/get-foreclosure-notice` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `document_id` | string | yes | FRCL-YYYY-NNNN Pattern: ^[Ff][Rr][Cc][Ll]-[0-9]{4}-[0-9]{1,6}$.  |

## Details

This API retrieves detailed filing and scheduling data for a single Harris County foreclosure notice, including file dates, sale dates, page counts, and a direct document PDF link. It requires a specific foreclosure document identifier formatted with a year and sequence number.

### Use cases

- Retrieving the direct PDF document link for an identified foreclosure notice.
- Verifying the scheduled auction or sale date for a specific property filing.
- Tracking recording timelines by comparing the notice filing date with the upcoming sale date.
- Looking up full document details using document IDs discovered via [cclerk-hctx/search-foreclosure-notices](search-foreclosure-notices.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cclerk-hctx/get-foreclosure-notice" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"document_id": "FRCL-2025-4592"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `document_id` | string | Yes | FRCL-YYYY-NNNN Pattern: ^[Ff][Rr][Cc][Ll]-[0-9]{4}-[0-9]{1,6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "notice": {
    "document_id": "FRCL-2025-4592",
    "file_date": "06/12/2025",
    "file_date_iso": "2025-06-12",
    "page_count": 1,
    "pdf_url": "https://www.cclerk.hctx.net/Applications/WebSearch/ViewECdocs.aspx?ID=bWXqGXasMeuE7YZXR3B2NTMpaBXnukMxGqAWQp70aL+oDRj10jLLyE+Ky7sCl8+rromhDoMwLmTJx6brECXf8++...",
    "sale_date": "10/06/2026",
    "sale_date_iso": "2026-10-06"
  },
  "observed_at_ms": 1798473572924,
  "source": "https://www.cclerk.hctx.net/Applications/WebSearch/FRCL_R.aspx"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `notice.document_id` | The unique Harris County foreclosure document identifier, such as FRCL-2025-4592. |
| `notice.file_date` | The date the notice was filed with the county clerk in MM/DD/YYYY format. |
| `notice.file_date_iso` | The date the notice was filed in ISO 8601 YYYY-MM-DD format. |
| `notice.page_count` | The total number of pages contained in the recorded notice document. |
| `notice.pdf_url` | The direct public URL to view or download the recorded notice PDF. |
| `notice.sale_date` | The scheduled foreclosure sale date in MM/DD/YYYY format. |
| `notice.sale_date_iso` | The scheduled foreclosure sale date in ISO 8601 YYYY-MM-DD format. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the record was retrieved. |
| `source` | The source URL on the Harris County Clerk portal where this record was indexed. |

### Notes

- The document_id parameter must match the pattern ^[Ff][Rr][Cc][Ll]-[0-9]{4}-[0-9]{1,6}$ (case-insensitive prefix 'FRCL' followed by a 4-digit year and numeric sequence).
- If the Clerk's index contains no matching record for the provided ID, the response indicates not_found.
- To look up unknown document IDs by date or party, use [cclerk-hctx/search-foreclosure-notices](search-foreclosure-notices.md).
- Data comes from Harris County Clerk records search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cclerk-hctx/get-foreclosure-notice.json`](../../../catalog/models/cclerk-hctx/get-foreclosure-notice.json) · Store page: https://www.sandbase.ai/model/cclerk-hctx/get-foreclosure-notice
