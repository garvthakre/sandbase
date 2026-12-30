# UK Sanctions List Search Designations API: pricing, parameters and code examples

`search-uk-sanctions-list-service-gov-uk/search-designations` · data API · UK Sanctions List Search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/uk-sanctions-list-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=search-uk-sanctions-list-service-gov-uk%2Fsearch-designations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find designations by name, alias or identifier, or to enumerate designations under a regime or filter.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=search-uk-sanctions-list-service-gov-uk%2Fsearch-designations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=search-uk-sanctions-list-service-gov-uk%2Fsearch-designations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "search-uk-sanctions-list-service-gov-uk/search-designations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('search-uk-sanctions-list-service-gov-uk/search-designations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("search-uk-sanctions-list-service-gov-uk/search-designations", {});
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
	result, err := c.Run(ctx, "search-uk-sanctions-list-service-gov-uk/search-designations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/search-uk-sanctions-list-service-gov-uk/search-designations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `exact` | boolean |  | Exact phrase matching (what the site does for a quoted query). Default false.  |
| `fuzzy` | boolean |  | Fuzzy matching (the site's 'Include similar spellings' option). Default false.  |
| `query` | string |  | Free text: a name, alias, OFSI Group ID (e.g. 17169), Unique ID (e.g. RUS3064), IMO number (e.g. IMO9368223) or words from the statement of reasons. Omit or leave empty to list every designation matching the filters…  |
| `regimes` | array |  | Regime short names as listed by list_filters().regimes[].value, e.g. ["Russia"] or ["Iran", "Syria"]. Unknown values are rejected as invalid_input.  |
| `page_size` | number |  | Hits per page. The site's own UI uses 50; up to 1000 was accepted during reconnaissance.  |
| `continuation` | string |  | The `next_continuation` of a previous page (the 0-based page number to fetch). return the same query and filters. Pattern: ^\d{1,6}$.  |
| `designated_to` | string |  | Latest designation date, inclusive, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `designated_from` | string |  | Earliest designation date, inclusive, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `designation_types` | array |  | Designation types to include.  |
| `sanctions_imposed` | array |  | Measures as listed by list_filters().sanctions_imposed[].value, e.g. ["Travel Ban", "Asset freeze"]. The API needs each measure as its full option object, so the program looks them up in the live vocabulary; unknown…  |
| `designation_sources` | array |  | Designation sources to include: UK autonomous, UN, or designations made under both.  |

## Details

This API searches the UK Sanctions List across names, aliases, OFSI Group IDs, document keys, IMO numbers, and statements of reasons. It accepts free-text queries, exact or fuzzy matching flags, date ranges, and categorical filters such as regime and entity type. An empty query returns paginated records for the entire sanctions register.

### Use cases

- Screen counterparty names or business aliases against the active UK sanctions register.
- Look up specific records directly using identifiers like an OFSI Group ID, IMO vessel number, or document key.
- Filter sanctions records by specific jurisdictional regimes such as Russia or Afghanistan.
- Export lists of newly designated individuals and entities within a specific date range.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/search-uk-sanctions-list-service-gov-uk/search-designations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | The `next_continuation` of a previous page (the 0-based page number to fetch). return the same query and filters. Pattern: ^\d{1,6}$. |
| `designated_from` | string | No | Earliest designation date, inclusive, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `designated_to` | string | No | Latest designation date, inclusive, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `designation_sources` | array<string> | No | Designation sources to include: UK autonomous, UN, or designations made under both. |
| `designation_types` | array<string> | No | Designation types to include. |
| `exact` | boolean | No | Exact phrase matching (what the site does for a quoted query). Default false. |
| `fuzzy` | boolean | No | Fuzzy matching (the site's 'Include similar spellings' option). Default false. |
| `page_size` | number | No | Hits per page. The site's own UI uses 50; up to 1000 was accepted during reconnaissance. |
| `query` | string | No | Free text: a name, alias, OFSI Group ID (e.g. 17169), Unique ID (e.g. RUS3064), IMO number (e.g. IMO9368223) or words from the statement of reasons. Omit or leave empty to list every designation matching the filters (the whole register when there are none). |
| `regimes` | array<string> | No | Regime short names as listed by list_filters().regimes[].value, e.g. ["Russia"] or ["Iran", "Syria"]. Unknown values are rejected as invalid_input. |
| `sanctions_imposed` | array<string> | No | Measures as listed by list_filters().sanctions_imposed[].value, e.g. ["Travel Ban", "Asset freeze"]. The API needs each measure as its full option object, so the program looks them up in the live vocabulary; unknown values are rejected as invalid_input. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "exact": false,
  "fuzzy": false,
  "hits": [
    {
      "date_designated": "2001-02-23",
      "designation_source": "UN",
      "document_key": "AFG0012",
      "entity_type": "Individual",
      "highlights": [],
      "ofsi_group_id": "7532",
      "primary_name": "ABDUL ZAHIR Shams  Ur-Rahman",
      "regime": "Afghanistan",
      "sanctions_imposed": "Asset freeze, Travel Ban",
      "score": 1,
      "url": "https://search-uk-sanctions-list.service.gov.uk/designations/AFG0012/Individual"
    }
  ],
  "next_continuation": "1",
  "observed_at_ms": 1798473574635,
  "page": 0,
  "page_size": 50,
  "query": "",
  "total_count": 6478
}
```

### Response fields

| Field | Meaning |
|---|---|
| `hits[].document_key` | The unique identifier assigned to the designation record, such as AFG0012 or RUS2106. |
| `hits[].primary_name` | The primary recorded name of the sanctioned individual, entity, or ship. |
| `hits[].entity_type` | The category of the subject, such as Individual, Entity, or Ship. |
| `hits[].regime` | The specific UK sanctions regime under which the designation was enacted. |
| `hits[].date_designated` | The date the sanction was imposed, formatted as an ISO 8601 date (YYYY-MM-DD). |
| `hits[].sanctions_imposed` | A comma-separated string listing the specific legal measures applied, such as asset freezes or travel bans. |
| `hits[].ofsi_group_id` | The numerical Office of Financial Sanctions Implementation group identifier, or null if unassigned. |
| `hits[].score` | The numeric relevance score generated by the search query engine. |
| `next_continuation` | The token (representing the next 0-based page index) to supply in the continuation request parameter to fetch subsequent results. |
| `total_count` | The total number of designation records matching the search query and applied filters. |

### Notes

- To retrieve the complete designation profile, use the `hits[].document_key` value with the [search-uk-sanctions-list-service-gov-uk/get-designation](get-designation.md) endpoint.
- Pagination is handled by passing the returned `next_continuation` value into the `continuation` field on subsequent requests while keeping other parameters identical.
- Valid values for `regimes` and `sanctions_imposed` filters must match known entries, which can be retrieved via [search-uk-sanctions-list-service-gov-uk/list-filters](list-filters.md).
- Data comes from UK Sanctions List Search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/search-uk-sanctions-list-service-gov-uk/search-designations.json`](../../../catalog/models/search-uk-sanctions-list-service-gov-uk/search-designations.json) · Store page: https://www.sandbase.ai/model/search-uk-sanctions-list-service-gov-uk/search-designations
