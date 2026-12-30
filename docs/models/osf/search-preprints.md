# Open Science Framework Search Preprints API: pricing, parameters and code examples

`osf/search-preprints` · data API · Open Science Framework · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/open-science-framework.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=osf%2Fsearch-preprints#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

When discovering recent open-access preprints on OSF Preprints, PsyArXiv, SocArXiv, or other OSF-hosted preprint servers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=osf%2Fsearch-preprints#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=osf%2Fsearch-preprints#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "osf/search-preprints"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('osf/search-preprints', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("osf/search-preprints", {});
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
	result, err := c.Run(ctx, "osf/search-preprints", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/osf/search-preprints` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `provider` | string |  | Optional preprint provider slug (e.g. 'osf', 'psyarxiv', 'socarxiv').  |
| `page_size` | number |  | Results per page (default 10).  |

## Details

This API retrieves public research preprints hosted on the Open Science Framework (OSF) and partner repositories like PsyArXiv and SocArXiv. It accepts optional pagination parameters and an optional provider slug to filter results by specific preprint servers. The response returns a list of preprint records containing titles, publication dates, descriptions, and URLs.

### Use cases

- Tracking newly published open-access manuscripts across specific disciplines such as psychology or sociology.
- Aggregating recent preprint metadata into an institutional research repository or discovery tool.
- Monitoring early research outputs associated with specific topical keywords or tags.
- Collecting preprint identifiers and web links for bibliographic and citation analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/osf/search-preprints" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page number (default 1). |
| `page_size` | number | No | Results per page (default 10). |
| `provider` | string | No | Optional preprint provider slug (e.g. 'osf', 'psyarxiv', 'socarxiv'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": {
    "next_page": 2
  },
  "page": 1,
  "page_size": 10,
  "preprints": [
    {
      "date_modified": "2026-12-27T14:27:52.600187",
      "date_published": "2026-12-27T14:27:52.450349",
      "description": "What is involved in the concept of remembering? According to the Causal Theory, someone remembers an event only if (1) the event occurred (Factivity), (2) th...",
      "doi": null,
      "id": "94p3w_v3",
      "is_published": true,
      "tags": [],
      "title": "What is the folk concept of remembering?",
      "url": "https://osf.io/94p3w_v3/"
    }
  ],
  "total": 208042
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | The current 1-based page number of the returned results. |
| `page_size` | The maximum number of preprint records included per page. |
| `total` | The total number of preprints matching the query criteria. |
| `continuation.next_page` | The 1-based index of the next available results page, or null if no further pages exist. |
| `preprints[].id` | The unique identifier of the preprint, often including a version suffix like '_v1'. |
| `preprints[].title` | The full title of the preprint manuscript. |
| `preprints[].description` | A summary or abstract text describing the preprint. |
| `preprints[].date_published` | The ISO 8601 timestamp indicating when the preprint was published. |
| `preprints[].tags` | An array of subject or keyword strings assigned to the preprint. |
| `preprints[].url` | The direct public web URL to view the preprint on OSF or its hosted server. |

### Notes

- Pagination uses 1-based indexing via `page` alongside `page_size`, and the next page index is provided in `continuation.next_page`.
- Filter by specific servers by supplying a valid repository slug in `provider`, such as 'osf', 'psyarxiv', or 'socarxiv'.
- To search broader project repositories and non-preprint OSF workspaces, use [osf/search-nodes](search-nodes.md).
- Data comes from Open Science Framework and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/osf/search-preprints.json`](../../../catalog/models/osf/search-preprints.json) · Store page: https://www.sandbase.ai/model/osf/search-preprints
