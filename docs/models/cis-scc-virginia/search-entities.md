# Virginia SCC Clerk's Information System Search Entities API: pricing, parameters and code examples

`cis-scc-virginia/search-entities` · data API · Virginia SCC Clerk's Information System · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/virginia-scc-clerk-s-information-system.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cis-scc-virginia%2Fsearch-entities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find an entity's business_id and SCC entity id; use get_entity for the full record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cis-scc-virginia%2Fsearch-entities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cis-scc-virginia%2Fsearch-entities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cis-scc-virginia/search-entities", "query": "Capital One Financial Corporation"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cis-scc-virginia/search-entities', {'query': 'Capital One Financial Corporation'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cis-scc-virginia/search-entities", {
  "query": "Capital One Financial Corporation"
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
	result, err := c.Run(ctx, "cis-scc-virginia/search-entities", sandbase.Params{
		"query": "Capital One Financial Corporation",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cis-scc-virginia/search-entities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based results page, 25 rows per page.  |
| `match` | string |  | The site's name search logic: Starts With (the site's default), Contains or Exact Match. Ignored for entity_id searches.  |
| `query` | string | yes | Entity name text (search_type entity_name) or an SCC entity id such as T0608648, F1725607 or 11035161 (search_type entity_id).  |
| `status` | string |  | Optional status filter (the site's Business Status select).  |
| `entity_type` | string |  | Optional entity type filter (the site's Business Type select).  |
| `search_type` | string |  | Which field the site searches: the entity name (SearchType=businessname) or the SCC entity id (SearchType=businessid).  |
| `jurisdiction` | string |  | Optional jurisdiction filter: entities formed in Virginia or foreign entities registered to do business in Virginia.  |

## Details

Search the Virginia SCC business entity registry (POST /EntitySearch/Index) by entity name (Starts With, Contains or Exact Match) or by SCC entity id, optionally filtered by entity type, status and jurisdiction (Virginia or foreign). Returns the results grid as displayed: SCC entity_id, entity name, name type (Legal Name or Fictitious Name), entity type, series-LLC flag, principal office address, registered agent name, status, plus the site's internal numeric business_id that get_entity, get_entity_filings, get_entity_agent_history and get_entity_name_history take. 25 rows per page; the site's pager is session-bound, so page N re-runs the search and asks the pager for page N on the same session. A search with no match is a valid empty result (the site's 'No records found with your search criteria.'), not an error. One entity id can return many rows (one per legal and fictitious name).

### When to use

Start here to find an entity's business_id and SCC entity id; use get_entity for the full record.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cis-scc-virginia/search-entities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Capital One Financial Corporation"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `entity_type` | string | No | Optional entity type filter (the site's Business Type select). |
| `jurisdiction` | string | No | Optional jurisdiction filter: entities formed in Virginia or foreign entities registered to do business in Virginia. |
| `match` | string | No | The site's name search logic: Starts With (the site's default), Contains or Exact Match. Ignored for entity_id searches. |
| `page` | number | No | 1-based results page, 25 rows per page. |
| `query` | string | Yes | Entity name text (search_type entity_name) or an SCC entity id such as T0608648, F1725607 or 11035161 (search_type entity_id). |
| `search_type` | string | No | Which field the site searches: the entity name (SearchType=businessname) or the SCC entity id (SearchType=businessid). |
| `status` | string | No | Optional status filter (the site's Business Status select). |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "match": "exact",
  "observed_at_ms": 1791012960762,
  "page": 1,
  "query": "Capital One Financial Corporation",
  "results": [
    {
      "business_id": "228610",
      "entity_id": "F1195066",
      "entity_name": "CAPITAL ONE FINANCIAL CORPORATION",
      "entity_type": "Stock Corporation",
      "name_type": "Legal Name",
      "principal_office_address": "1680 Capital One Dr, Mc Lean, VA, 22102 - 3407, USA",
      "registered_agent_name": "CORPORATION SERVICE COMPANY",
      "series_llc": null,
      "source_url": "https://cis.scc.virginia.gov/EntitySearch/BusinessInformation?businessId=228610&source=FromEntityResult&isSeries=false",
      "status": "Active"
    }
  ],
  "search_type": "entity_name",
  "source_url": "https://cis.scc.virginia.gov/EntitySearch/Index",
  "total_pages": 1,
  "total_records": 1
}
```

### Notes

- Data comes from Virginia SCC Clerk's Information System and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cis-scc-virginia/search-entities.json`](../../../catalog/models/cis-scc-virginia/search-entities.json) · Store page: https://www.sandbase.ai/model/cis-scc-virginia/search-entities
