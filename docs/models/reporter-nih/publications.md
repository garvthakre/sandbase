# NIH RePORTER Publications API: pricing, parameters and code examples

`reporter-nih/publications` · data API · NIH RePORTER · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nih-reporter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=reporter-nih%2Fpublications#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List the papers a grant produced; fetch their titles and abstracts from PubMed with the PMIDs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=reporter-nih%2Fpublications#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=reporter-nih%2Fpublications#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "reporter-nih/publications", "core_project_num": "P01CA244114"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('reporter-nih/publications', {'core_project_num': 'P01CA244114'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("reporter-nih/publications", {
  "core_project_num": "P01CA244114"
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
	result, err := c.Run(ctx, "reporter-nih/publications", sandbase.Params{
		"core_project_num": "P01CA244114",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/reporter-nih/publications` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `offset` | number |  | Rows to skip; pass next_offset from the previous page. RePORTER pages no further than offset 9,999.  |
| `core_project_num` | string | yes | Core project number, e.g. P01CA244114. A full project number such as 5P01CA244114-05 is reduced to its core. Pattern: ^\s*[A-Za-z0-9-]+\s*$.  |

## Details

This API returns PubMed publications that cite and acknowledge a specific NIH core project, sorted newest first. It requires a core project number such as P01CA244114, with optional pagination controls for row limits and offsets.

### Use cases

- List all scientific papers produced by a specific research grant.
- Collect PubMed IDs (PMIDs) to fetch article titles, abstracts, and author details from PubMed.
- Track ongoing publication output for active multi-year NIH awards.
- Map specific grant application IDs to the journal articles that cite them.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/reporter-nih/publications" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"core_project_num": "P01CA244114"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `core_project_num` | string | Yes | Core project number, e.g. P01CA244114. A full project number such as 5P01CA244114-05 is reduced to its core. Pattern: ^\s*[A-Za-z0-9-]+\s*$. |
| `limit` | number | No | Limit. |
| `offset` | number | No | Rows to skip; pass next_offset from the previous page. RePORTER pages no further than offset 9,999. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "core_project_num": "P01CA244114",
  "limit": 25,
  "next_offset": null,
  "observed_at_ms": 1798473313372,
  "offset": 0,
  "publications": [
    {
      "appl_id": 11171443,
      "core_project_num": "P01CA244114",
      "pmid": 41811433,
      "pubmed_url": "https://pubmed.ncbi.nlm.nih.gov/41811433/"
    }
  ],
  "total": 16
}
```

### Response fields

| Field | Meaning |
|---|---|
| `core_project_num` | The normalized NIH core project identifier passed in the query. |
| `limit` | Maximum number of publication records requested per page. |
| `offset` | Number of publication records skipped before returning results. |
| `next_offset` | Offset value to pass in the next request for pagination, or null if there are no more pages. |
| `observed_at_ms` | Unix timestamp in milliseconds when the query was processed. |
| `total` | Total number of publications associated with the core project. |
| `publications[].appl_id` | Unique NIH grant application identifier that directly acknowledges or cites the paper. |
| `publications[].core_project_num` | Core project identifier linked to the publication. |
| `publications[].pmid` | PubMed identifier (PMID) for the citing publication. |
| `publications[].pubmed_url` | Direct URL to view the article citation and abstract on PubMed. |

### Notes

- Full project numbers like 5P01CA244114-05 are automatically stripped down to their core project number (P01CA244114).
- Pagination uses `offset` and `limit`, with RePORTER capping the maximum offset at 9,999.
- A valid project with no linked papers returns an empty `publications` array, whereas an invalid or unknown project number returns a not_found error.
- To retrieve metadata about the underlying grant award rather than its papers, use [reporter-nih/project](project.md).
- Data comes from NIH RePORTER and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/reporter-nih/publications.json`](../../../catalog/models/reporter-nih/publications.json) · Store page: https://www.sandbase.ai/model/reporter-nih/publications
