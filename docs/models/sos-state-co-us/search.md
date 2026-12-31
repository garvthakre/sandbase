# Colorado Secretary of State Entity Search API: pricing, parameters and code examples

`sos-state-co-us/search` · data API · Colorado Secretary of State · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/colorado-secretary-of-state.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sos-state-co-us%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find the 11-digit entity_id for `entity` and `filings`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sos-state-co-us%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sos-state-co-us%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sos-state-co-us/search", "name": "Animal Clinic"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sos-state-co-us/search', {'name': 'Animal Clinic'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sos-state-co-us/search", {
  "name": "Animal Clinic"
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
	result, err := c.Run(ctx, "sos-state-co-us/search", sandbase.Params{
		"name": "Animal Clinic",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sos-state-co-us/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string | yes | Business name, trade name or trademark text. The site matches every record whose name has a word starting with this text (a multi-word text as a phrase), case-insensitive, and caps the result set at a few hundred…  |
| `page` | number |  | 1-based results page (about 20 rows per page). Each page costs a fresh search session on the site.  |

## Details

This API searches the Colorado Secretary of State business registry by business name, trade name, or trademark text. It returns matching registration events, status values, formation dates, and 11-digit entity identifiers across paginated result sets. It requires a query string and optionally accepts a page number.

### Use cases

- Find an entity's 11-digit Colorado ID number before querying detailed business records.
- Verify whether a proposed trade name or corporate name is already registered in Colorado.
- Track historical registration events such as original formation, name changes, or withdrawals.
- Check the current registration standing of a known Colorado company.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sos-state-co-us/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Animal Clinic"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes | Business name, trade name or trademark text. The site matches every record whose name has a word starting with this text (a multi-word text as a phrase), case-insensitive, and caps the result set at a few hundred records: `Animal Clinic` (about 330 rows) passes, common words such as `Denver`, `Veterinary` or `Animal Hospital` exceed the cap and fail with invalid_input (issue code too_many_matches). There is no status, city, county or address filter to narrow with; add a distinguishing word of the name instead. |
| `page` | number | No | 1-based results page (about 20 rows per page). Each page costs a fresh search session on the site. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798473477080,
  "page": 1,
  "pages": 17,
  "query": "Animal Clinic",
  "results": [
    {
      "document_id": "19901072213",
      "entity_id": "19901072213",
      "event": "Articles of Incorporation",
      "form": "DPC",
      "formation_date": "1990-07-02",
      "name": "4 PAWS ANIMAL CLINIC, P.C.",
      "record_kind": "entity",
      "source_url": "https://www.sos.state.co.us/biz/BusinessEntityDetail.do?quitButtonDestination=BusinessEntityResults&nameTyp=ENT&masterFileId=19901072213&entityId2=1990107221...",
      "status": "Good Standing"
    }
  ],
  "source_url": "https://www.sos.state.co.us/biz/BusinessEntityCriteriaExt.do",
  "total": 330
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds recording when the registry was queried. |
| `page` | Current 1-based page number of the search results. |
| `pages` | Total number of result pages available for the query. |
| `total` | Total number of matching record events found across all pages. |
| `results[].entity_id` | 11-digit string identifier assigned by the state to the business entity. |
| `results[].document_id` | 11-digit filing document identifier associated with the specific event. |
| `results[].name` | Registered business name, trade name, or trademark string. |
| `results[].event` | Type of filing or registry event, such as 'Articles of Incorporation' or 'Trade Name'. |
| `results[].status` | Entity status associated with the record, such as 'Good Standing', 'Withdrawn', or 'Name Changed'. |
| `results[].formation_date` | Formation or initial filing date formatted as YYYY-MM-DD. |

### Notes

- Queries match words starting with the input text case-insensitively, but terms returning more than a few hundred records trigger an `invalid_input` error with issue code `too_many_matches`.
- Results contain one row per record event rather than one per entity, meaning an entity can appear multiple times across the results.
- No filters exist for status, city, or county; pass the returned `entity_id` to [sos-state-co-us/entity](entity.md) to retrieve full entity addresses and details, or to [sos-state-co-us/filings](filings.md) for filing history.
- Data comes from Colorado Secretary of State and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sos-state-co-us/search.json`](../../../catalog/models/sos-state-co-us/search.json) · Store page: https://www.sandbase.ai/model/sos-state-co-us/search
