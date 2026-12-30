# California Courts Forms List API: pricing, parameters and code examples

`courts-ca/forms-list` · data API · California Courts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/california-courts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=courts-ca%2Fforms-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To enumerate every court form.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=courts-ca%2Fforms-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=courts-ca%2Fforms-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "courts-ca/forms-list"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('courts-ca/forms-list', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("courts-ca/forms-list", {});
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
	result, err := c.Run(ctx, "courts-ca/forms-list", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/courts-ca/forms-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based page index (`?page=N`).  |

## Details

This API returns paginated lists of California Judicial Council court forms from the complete official catalog, providing 100 forms per page. It accepts a single optional query parameter specifying the zero-based page index. Use this endpoint to systematically enumerate all state court forms rather than querying by keyword.

### Use cases

- Crawling the entire Judicial Council form catalog to build and maintain a local database of California court forms.
- Auditing mandatory versus optional form classifications across all practice areas in California courts.
- Scanning form effective dates across pages to detect newly revised or scheduled court documents.
- Harvesting direct PDF download links to keep document automation templates current.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/courts-ca/forms-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Zero-based page index (`?page=N`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "forms": [
    {
      "effective_date": "2026-01-01",
      "form_number": "ADOPT-050-INFO",
      "info_url": "https://selfhelp.courts.ca.gov/jcc-form/ADOPT-050-INFO",
      "mandatory": false,
      "pdf_url": "https://www.courts.ca.gov/documents/adopt050info.pdf",
      "title": "How to Adopt a Child in California"
    }
  ],
  "last_page": 16,
  "next_page": 1,
  "observed_at_ms": 1798473692405,
  "page": 0,
  "url": "https://selfhelp.courts.ca.gov/find-forms/all?page=0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `forms[].form_number` | The official alphanumeric identifier assigned to the court form. |
| `forms[].title` | The full descriptive title of the court form. |
| `forms[].effective_date` | The date the form takes effect or was last revised, formatted as YYYY-MM-DD. |
| `forms[].mandatory` | A boolean indicating whether use of the form is legally required (true) or optional (false). |
| `forms[].pdf_url` | Direct URL to download the blank PDF version of the form. |
| `forms[].info_url` | The web URL providing instructions and informational context for the form on the California Courts self-help site. |
| `page` | The zero-based page index of the current response. |
| `next_page` | The zero-based index of the following page, or null if the entire catalog has been traversed. |
| `last_page` | The zero-based index of the final page available in the catalog. |
| `observed_at_ms` | The Unix timestamp in milliseconds recording when the catalog data was captured. |

### Notes

- Pagination is zero-based via the `page` parameter, with each page serving 100 forms until `next_page` is null (approximately 17 pages total).
- To look up a specific form by number or search by topic, prefer [courts-ca/forms-search](forms-search.md) instead of enumerating the full list.
- To retrieve detailed metadata or instructional content for a single form, use [courts-ca/form](form.md).
- Data comes from California Courts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/courts-ca/forms-list.json`](../../../catalog/models/courts-ca/forms-list.json) · Store page: https://www.sandbase.ai/model/courts-ca/forms-list
