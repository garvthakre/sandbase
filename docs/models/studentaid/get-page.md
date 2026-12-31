# Federal Student Aid Page Content API: pricing, parameters and code examples

`studentaid/get-page` · data API · Federal Student Aid · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-student-aid.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=studentaid%2Fget-page#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Reading structured guidance, eligibility rules, loan terms, or Data Center content from a studentaid.gov path or URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=studentaid%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=studentaid%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "studentaid/get-page", "path": "understand-aid/types/loans"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('studentaid/get-page', {'path': 'understand-aid/types/loans'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("studentaid/get-page", {
  "path": "understand-aid/types/loans"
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
	result, err := c.Run(ctx, "studentaid/get-page", sandbase.Params{
		"path": "understand-aid/types/loans",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/studentaid/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Canonical studentaid.gov page URL.  |
| `path` | string |  | Relative page path without .json (e.g. understand-aid/types/loans, data-center/student/portfolio).  |

## Details

This API retrieves structured content for public guidance, aid, and Data Center pages from studentaid.gov. It accepts either a relative path or a canonical URL and returns page metadata, text sections, and related links.

### Use cases

- Displaying official federal loan types and repayment terms inside a student advising app.
- Extracting current FAFSA guidance and eligibility rules for automated compliance checks.
- Monitoring studentaid.gov pages for textual updates to federal financial aid policies.
- Fetching metadata and document download links from Data Center portfolio pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/studentaid/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "understand-aid/types/loans"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | No | Relative page path without .json (e.g. understand-aid/types/loans, data-center/student/portfolio). |
| `url` | string | No | Canonical studentaid.gov page URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_group": null,
  "data_files": [],
  "description": "Federal student loans for college or career school include Direct Subsidized and Unsubsidized Loans, PLUS loans, and Direct Consolidation Loans.",
  "id": "33565",
  "language": "en",
  "related_links": [
    {
      "title": "Federal Versus Private Loans",
      "url": "https://studentaid.gov/understand-aid/types/loans/federal-vs-private"
    }
  ],
  "text_blocks": [
    "Fast Facts"
  ],
  "title": "Loans",
  "url": "https://studentaid.gov/understand-aid/types/loans"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier for the content node in the CMS. |
| `title` | The main page heading or document title. |
| `description` | A short summary or meta description of the page content. |
| `language` | Two-letter language code for the page content, such as "en". |
| `url` | Canonical public URL of the page on studentaid.gov. |
| `text_blocks[]` | Sequential paragraphs, headers, and plain-text body segments from the page content. |
| `related_links[].title` | Anchor text or label for a related page link. |
| `related_links[].url` | Destination URL for the related page link. |

### Notes

- Supply either "path" (without leading slashes or ".json") or "url" to target a specific page.
- To find relevant paths by keyword before fetching page details, use [studentaid/search-pages](search-pages.md).
- To browse structured report paths specifically for student loan portfolio data, use [studentaid/list-data-center-reports](list-data-center-reports.md).
- Data comes from Federal Student Aid and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/studentaid/get-page.json`](../../../catalog/models/studentaid/get-page.json) · Store page: https://www.sandbase.ai/model/studentaid/get-page
