# Federal Register Issue Toc API: pricing, parameters and code examples

`federalregister/issue-toc` · data API · Federal Register · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-register.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=federalregister%2Fissue-toc#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Everything published on a given day, by agency; `not_found` on days without an issue (weekends, federal holidays).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=federalregister%2Fissue-toc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=federalregister%2Fissue-toc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "federalregister/issue-toc", "publication_date": "2026-10-23"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('federalregister/issue-toc', {'publication_date': '2026-10-23'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("federalregister/issue-toc", {
  "publication_date": "2026-10-23"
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
	result, err := c.Run(ctx, "federalregister/issue-toc", sandbase.Params{
		"publication_date": "2026-10-23",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/federalregister/issue-toc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `agency` | string |  | Only this agency's entry. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |
| `publication_date` | string | yes | Issue date (YYYY-MM-DD). The Federal Register posts on federal business days; other dates are `not_found`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns the complete table of contents for a specified daily issue of the Federal Register, organized by agency and document category. It requires a publication date in YYYY-MM-DD format and optionally accepts an agency slug to filter entries to a single agency.

### Use cases

- Compile a daily digest of all federal regulatory actions published on a specific business day.
- Monitor a specific agency's daily publications such as rules, proposed rules, and notices.
- Extract newly assigned document numbers to fetch full text or metadata using [federalregister/get-document](get-document.md).
- Identify cross-referenced agency entries and subordinate bureaus for published notices.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/federalregister/issue-toc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"publication_date": "2026-10-23"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency` | string | No | Only this agency's entry. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |
| `publication_date` | string | Yes | Issue date (YYYY-MM-DD). The Federal Register posts on federal business days; other dates are `not_found`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agencies": [
    {
      "document_categories": [
        {
          "documents": [
            {
              "document_numbers": [
                "2026-21663"
              ],
              "subject_1": "Agency Information Collection Activities; Proposals, Submissions, and Approvals:",
              "subject_2": "Federal Seed Act Labeling and Enforcement",
              "subject_3": null
            }
          ],
          "type": "Notice"
        }
      ],
      "name": "Agricultural Marketing Service",
      "see_also": [],
      "slug": "agricultural-marketing-service"
    }
  ],
  "agency_count": 45,
  "document_count": 82,
  "observed_at_ms": 1798442570061,
  "publication_date": "2026-10-23",
  "source_url": "https://www.federalregister.gov/api/v1/issues/2026-10-23.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_date` | The issue publication date in YYYY-MM-DD format. |
| `agency_count` | The total number of agencies with published entries in this issue. |
| `document_count` | The total number of documents published across all agencies in this issue. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the issue data was retrieved or processed. |
| `agencies[].name` | The display name of the federal agency or sub-agency. |
| `agencies[].slug` | The URL-safe kebab-case identifier for the agency. |
| `agencies[].see_also[].slug` | The identifier of a related agency or sub-agency associated with the publication. |
| `agencies[].document_categories[].type` | The category classification of the entries, such as Notice, Rule, or Proposed Rule. |
| `agencies[].document_categories[].documents[].document_numbers[]` | The unique federal document identifier string, such as 2026-21663. |
| `agencies[].document_categories[].documents[].subject_1` | The primary subject line or action description for the document. |

### Notes

- The publication_date parameter must be in YYYY-MM-DD format; queries for non-issue dates like weekends and federal holidays return a not_found error.
- The agency parameter accepts a kebab-case slug (for example, 'agricultural-marketing-service') matching the list available via [federalregister/agencies](agencies.md).
- Each document item can include hierarchical subject headings across subject_1, subject_2, and subject_3, with unused levels set to null.
- Data comes from Federal Register and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/federalregister/issue-toc.json`](../../../catalog/models/federalregister/issue-toc.json) · Store page: https://www.sandbase.ai/model/federalregister/issue-toc
