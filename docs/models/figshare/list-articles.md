# Figshare (figshare.com) List Articles API: pricing, parameters and code examples

`figshare/list-articles` · data API · Figshare (figshare.com) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/figshare-figshare-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=figshare%2Flist-articles#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

When browsing the latest public datasets, figures, or software published on Figshare.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=figshare%2Flist-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=figshare%2Flist-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "figshare/list-articles"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('figshare/list-articles', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("figshare/list-articles", {});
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
	result, err := c.Run(ctx, "figshare/list-articles", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/figshare/list-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `order` | string |  | Optional sort field.  |
| `item_type` | number |  | Optional Figshare item_type ID.  |
| `page_size` | number |  | Results per page (default 10).  |
| `order_direction` | string |  | Optional sort direction.  |

## Details

This endpoint retrieves a paginated list of publicly available research outputs published on Figshare, including datasets, figures, and journal contributions. Requests can be sent without parameters to fetch recent articles or filtered by item type ID and sort criteria. Each record provides essential metadata, DOIs, publication timestamps, and API links for full record details.

### Use cases

- Tracking newly published datasets and figures across the repository in chronological order.
- Filtering public scholarly outputs by specific item types such as software or journal contributions.
- Collecting publication DOIs and article IDs for automated research citation tracking.
- Gathering article identifiers to query complete record details with the get-article endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/figshare/list-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `item_type` | number | No | Optional Figshare item_type ID. |
| `order` | string | No | Optional sort field. |
| `order_direction` | string | No | Optional sort direction. |
| `page` | number | No | 1-based page number (default 1). |
| `page_size` | number | No | Results per page (default 10). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "articles": [
    {
      "api_url": "https://api.figshare.com/v2/articles/35501313",
      "defined_type_name": "journal contribution",
      "doi": "10.1021/acs.orglett.6c04836.s001",
      "id": 35501313,
      "modified_date": "2026-12-28T07:10:17Z",
      "published_date": "2026-12-28T07:10:17Z",
      "title": "Alkene-Enabled\nRadical Relay for Photocatalytic Three-Component\nCross-Coupling with Glycine Esters and Diazo Compounds",
      "url": "https://acs.figshare.com/articles/journal_contribution/Alkene-Enabled_Radical_Relay_for_Photocatalytic_Three-Component_Cross-Coupling_with_Glycine_Esters_and..."
    }
  ],
  "continuation": {
    "next_page": 2
  },
  "page": 1,
  "page_size": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `articles[]` | List of public article summary records matching the request criteria. |
| `articles[].id` | Unique integer identifier for the Figshare article. |
| `articles[].title` | Title or primary filename of the published research output. |
| `articles[].doi` | Digital Object Identifier (DOI) assigned to the published item. |
| `articles[].defined_type_name` | Category name for the research output, such as 'dataset' or 'journal contribution'. |
| `articles[].published_date` | ISO 8601 UTC timestamp indicating when the item was made publicly accessible. |
| `articles[].modified_date` | ISO 8601 UTC timestamp showing when the item metadata or content was last updated. |
| `articles[].url` | Web browser URL for viewing the article on its host portal. |
| `continuation.next_page` | Next 1-based page number to request when further results are available. |
| `page_size` | Number of article records requested and returned per page. |

### Notes

- Pagination is 1-based using the page parameter (default 1) and page_size (default 10).
- Results can be sorted using order (such as published_date) combined with order_direction (such as asc or desc).
- To look up the complete file manifests and extended metadata for an item, pass articles[].id to [figshare/get-article](get-article.md).
- Data comes from Figshare (figshare.com) and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/figshare/list-articles.json`](../../../catalog/models/figshare/list-articles.json) · Store page: https://www.sandbase.ai/model/figshare/list-articles
