# Missouri Secretary of State Search Entities API: pricing, parameters and code examples

`bsd-sos-mo/search-entities` · data API · Missouri Secretary of State · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/missouri-secretary-of-state.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bsd-sos-mo%2Fsearch-entities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You know (part of) a Missouri business name or a charter number (LC1041362, LP0013885, FL001415560, 00123456 ...) and need the entity's internal id, status, type or registered agent, or want to page through all matches.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bsd-sos-mo%2Fsearch-entities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bsd-sos-mo%2Fsearch-entities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bsd-sos-mo/search-entities", "query": "LC1041362"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bsd-sos-mo/search-entities', {'query': 'LC1041362'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bsd-sos-mo/search-entities", {
  "query": "LC1041362"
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
	result, err := c.Run(ctx, "bsd-sos-mo/search-entities", sandbase.Params{
		"query": "LC1041362",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bsd-sos-mo/search-entities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based results page (20 rows per page). Pages after the first are reached by replaying the search and paging the grid; each page costs its own requests.  |
| `match` | string |  | Name search method (business_name only): Starting With (default), All Words, Any Word or Exact Match. The site advises including corporate designations (Inc., LLC) and punctuation only for exact matches.  |
| `query` | string | yes | Business name text (search_type business_name) or a charter number (search_type charter_number).  |
| `active_only` | boolean |  | business_name only: tick the site's 'Only Active Corporations' box.  |
| `search_type` | string |  | Which registry search to run: the Business Name search (default) or the Charter No. search.  |

## Details

This API searches the Missouri Secretary of State business registry by business name or charter number. It returns a paginated list of matching entity rows containing details such as charter numbers, entity types, statuses, creation dates, and registered agents. Queries require either a text string for name matching or a specific charter number.

### Use cases

- Look up an internal Missouri entity ID using an organization's business name.
- Check the legal status and registered agent of a company by its Missouri charter number.
- Find previous legal names associated with a registered Missouri business.
- Filter and paginate through all active corporations matching a specific name prefix.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bsd-sos-mo/search-entities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "LC1041362"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `active_only` | boolean | No | business_name only: tick the site's 'Only Active Corporations' box. |
| `match` | string | No | Name search method (business_name only): Starting With (default), All Words, Any Word or Exact Match. The site advises including corporate designations (Inc., LLC) and punctuation only for exact matches. |
| `page` | number | No | 1-based results page (20 rows per page). Pages after the first are reached by replaying the search and paging the grid; each page costs its own requests. |
| `query` | string | Yes | Business name text (search_type business_name) or a charter number (search_type charter_number). |
| `search_type` | string | No | Which registry search to run: the Business Name search (default) or the Charter No. search. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 0,
  "items_from": 0,
  "items_to": 0,
  "observed_at_ms": 1798473404139,
  "page": 1,
  "page_count": 1,
  "query": {
    "active_only": false,
    "match": "starts_with",
    "query": "LC1041362",
    "search_type": "business_name"
  },
  "results": [],
  "source_url": "https://bsd.sos.mo.gov/BusinessEntity/BESearch.aspx",
  "total": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of entity records returned in the current page. |
| `items_from` | The 1-based index of the first result item displayed on this page. |
| `items_to` | The 1-based index of the last result item displayed on this page. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the search request was processed. |
| `page` | The current 1-based page number of the result set. |
| `page_count` | The total number of result pages available for the query. |
| `query.search_type` | The search mode used for the lookup, such as 'business_name' or 'charter_number'. |
| `results` | An array of entity search results matching the query criteria. |
| `source_url` | The direct Missouri Secretary of State web URL where the search was executed. |
| `total` | The total count of entity records matching the search query across all pages. |

### Notes

- Results return up to 20 rows per page; set `page` to access subsequent result sets.
- When searching by charter number, set `search_type` to `charter_number` rather than the default `business_name`.
- Searches that yield no matching entities return HTTP 200 with an empty `results` array and `total` set to 0.
- To inspect full company filings and details after finding an entity's ID, query [bsd-sos-mo/get-entity](get-entity.md).
- Data comes from Missouri Secretary of State and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bsd-sos-mo/search-entities.json`](../../../catalog/models/bsd-sos-mo/search-entities.json) · Store page: https://www.sandbase.ai/model/bsd-sos-mo/search-entities
