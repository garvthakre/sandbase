# GovInfo Document Text API: pricing, parameters and code examples

`govinfo/document-text` · data API · GovInfo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/govinfo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=govinfo%2Fdocument-text#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read the official text of a section, bill, law or other document after `uscode_section`, `uscode_section_versions`, `search` or `browse_collection` returned its ids.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=govinfo%2Fdocument-text#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=govinfo%2Fdocument-text#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "govinfo/document-text", "granule_id": "USCODE-2024-title18-partI-chap110-sec2256", "package_id": "USCODE-2024-title18"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('govinfo/document-text', {'granule_id': 'USCODE-2024-title18-partI-chap110-sec2256', 'package_id': 'USCODE-2024-title18'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("govinfo/document-text", {
  "granule_id": "USCODE-2024-title18-partI-chap110-sec2256",
  "package_id": "USCODE-2024-title18"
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
	result, err := c.Run(ctx, "govinfo/document-text", sandbase.Params{
		"granule_id": "USCODE-2024-title18-partI-chap110-sec2256",
		"package_id": "USCODE-2024-title18",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/govinfo/document-text` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A govinfo.gov content URL (`/content/pkg/{package_id}/html/{id}.htm`) or details URL instead of the ids.  |
| `granule_id` | string |  | Granule id; omit for the package-level document. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{1,160}$.  |
| `package_id` | string |  | Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{1,120}$.  |

## Details

This endpoint extracts plain text and structural metadata from a GovInfo document's HTML release. It accepts either a package identifier and optional granule identifier, or a direct GovInfo content or details URL. The response includes parsed plain text with resolved HTML entities, document headings, and hierarchy paths.

### Use cases

- Read the full textual content of a specific U.S. Code section found via search or browse endpoints.
- Ingest standardized, plain-text federal statutory language into a legal research database or indexing pipeline.
- Extract clean text from congressional bills, public laws, or hearings using a pasted GovInfo URL.
- Check the effective currency date of an individual statute section using the current_through field.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/govinfo/document-text" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"granule_id": "USCODE-2024-title18-partI-chap110-sec2256", "package_id": "USCODE-2024-title18"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `granule_id` | string | No | Granule id; omit for the package-level document. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{1,160}$. |
| `package_id` | string | No | Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{1,120}$. |
| `url` | string | No | A govinfo.gov content URL (`/content/pkg/{package_id}/html/{id}.htm`) or details URL instead of the ids. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "current_through": "20250106",
  "details_url": "https://www.govinfo.gov/app/details/USCODE-2024-title18/USCODE-2024-title18-partI-chap110-sec2256",
  "granule_id": "USCODE-2024-title18-partI-chap110-sec2256",
  "heading": "§2256. Definitions for chapter",
  "hierarchy": [
    "TITLE 18-CRIMES AND CRIMINAL PROCEDURE"
  ],
  "last_modified": "Thu, 25 Sep 2025 00:05:03 GMT",
  "observed_at_ms": 1798442940951,
  "package_id": "USCODE-2024-title18",
  "page_title": "U.S.C. Title 18 - CRIMES AND CRIMINAL PROCEDURE",
  "source_url": "https://www.govinfo.gov/content/pkg/USCODE-2024-title18/html/USCODE-2024-title18-partI-chap110-sec2256.htm",
  "text": "18 U.S.C.\nUnited States Code, 2024 Edition\nTitle 18 - CRIMES AND CRIMINAL PROCEDURE\nPART I - CRIMES\nCHAPTER 110 - SEXUAL EXPLOITATION AND OTHER ABUSE OF CHIL..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `current_through` | Currency date for U.S. Code materials in YYYYMMDD format, if available. |
| `details_url` | Official GovInfo details webpage URL for the document or granule. |
| `granule_id` | Specific granule identifier within the package, matching the request if provided. |
| `heading` | Document section heading or title extracted from the HTML. |
| `hierarchy[]` | Ordered structural breadcrumbs such as title, part, and chapter names. |
| `last_modified` | HTTP date string indicating when the source file was last updated on GovInfo. |
| `observed_at_ms` | Timestamp in milliseconds since Unix epoch when the document was fetched. |
| `package_id` | Unique identifier for the parent publication package. |
| `text` | Full text of the document with HTML entities resolved and paragraphs separated by newlines. |

### Notes

- Target documents by providing `package_id` (and optional `granule_id`) or by providing a full GovInfo URL in `url`.
- Package-level HTML files exceeding 4 MB (such as complete U.S. Code titles) are rejected; supply a specific `granule_id` to retrieve individual sections.
- Invalid or non-existent document identifiers return a `not_found` error.
- Identifiers for targeted sections can be located using [govinfo/search](search.md) or [govinfo/uscode-section](uscode-section.md).
- Data comes from GovInfo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/govinfo/document-text.json`](../../../catalog/models/govinfo/document-text.json) · Store page: https://www.sandbase.ai/model/govinfo/document-text
