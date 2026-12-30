# East Baton Rouge Parish open data Code Enforcement Search Code Cases API: pricing, parameters and code examples

`data-brla/code-enforcement-search-code-cases` · data API · East Baton Rouge Parish open data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/east-baton-rouge-parish-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-brla%2Fcode-enforcement-search-code-cases#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Blight and condemnation history of a Baton Rouge address or ZIP, open condemnations awaiting demolition, demolition contractors' caseloads, or polling for changed cases with updated_since and sort updated_desc.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-brla%2Fcode-enforcement-search-code-cases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-brla%2Fcode-enforcement-search-code-cases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-brla/code-enforcement-search-code-cases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-brla/code-enforcement-search-code-cases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-brla/code-enforcement-search-code-cases", {});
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
	result, err := c.Run(ctx, "data-brla/code-enforcement-search-code-cases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-brla/code-enforcement-search-code-cases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Five-digit ZIP of the site (70815). Pattern: ^[0-9]{5}$.  |
| `sort` | string |  | condemned_desc: newest condemnation first (cases without a date last); updated_desc: most recently modified first.  |
| `limit` | number |  | Rows per page (1-100).  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$.  |
| `status` | string |  | Words of the case status: condemned open, condemned hold, demolished, rescinded, permit issued, follow up.  |
| `contractor` | string |  | Demolition contractor or crew words (blight crew, cb morgan).  |
| `address_param` | string |  | Street address words in order, case-insensitive (beech st, 4017 n foster).  |
| `updated_since` | string |  | YYYY-MM-DD or RFC 3339: only cases the city's system modified on or after that day (lastmod_date, UTC, day precision). Pair with sort updated_desc to poll for changes. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}([Tt…  |
| `condemned_since` | string |  | Only cases condemned on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `condemned_until` | string |  | Only cases condemned on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API retrieves blight condemnation case records from East Baton Rouge Parish, tracking properties slated for or undergoing demolition. Users can filter results by street address, ZIP code, case status, demolition contractor, condemnation date window, or modification timestamp. Searches sort by newest condemnation date by default or by most recently modified record.

### Use cases

- Look up condemnation and blight enforcement history for a specific street address or ZIP code in Baton Rouge.
- Identify open condemnation cases awaiting demolition order issuance, asbestos testing, or utility shutoffs.
- Track caseloads, assignments, and estimated costs across active demolition contractors.
- Poll for recently modified cases and status changes using updated_since and descending update order.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-brla/code-enforcement-search-code-cases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Street address words in order, case-insensitive (beech st, 4017 n foster). |
| `condemned_since` | string | No | Only cases condemned on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `condemned_until` | string | No | Only cases condemned on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `contractor` | string | No | Demolition contractor or crew words (blight crew, cb morgan). |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$. |
| `limit` | number | No | Rows per page (1-100). |
| `sort` | string | No | condemned_desc: newest condemnation first (cases without a date last); updated_desc: most recently modified first. |
| `status` | string | No | Words of the case status: condemned open, condemned hold, demolished, rescinded, permit issued, follow up. |
| `updated_since` | string | No | YYYY-MM-DD or RFC 3339: only cases the city's system modified on or after that day (lastmod_date, UTC, day precision). Pair with sort updated_desc to poll for changes. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}([Tt ][0-9]{2}:[0-9]{2}:[0-9]{2}(\.[0-9]+)?([Zz]/[+-][0-9]{2}:[0-9]{2}))?$. |
| `zip` | string | No | Five-digit ZIP of the site (70815). Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "uu23-j77y",
    "name": "Condemnations",
    "portal": "data.brla.gov",
    "updated_at": "2026-10-02T13:32:20Z",
    "url": "https://data.brla.gov/d/uu23-j77y"
  },
  "jurisdiction": {
    "county": "East Baton Rouge Parish",
    "name": "East Baton Rouge Parish",
    "state": "LA"
  },
  "license": {
    "attribution": "City of Baton Rouge-Parish of East Baton Rouge",
    "name": "Public Domain",
    "url": "https://data.brla.gov/d/uu23-j77y"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473781005,
  "records": [
    {
      "address": "1557 APPLE ST",
      "alternate_address": null,
      "asbestos_testing": "READY FOR TESTING",
      "case_id": "BC-110584",
      "case_type": "Condemnation",
      "city": "BATON ROUGE",
      "condemnation_id": "1171",
      "condemned_date": "2026-09-23",
      "contractor": null,
      "council_district": 10,
      "demolition_cost_usd": 4800,
      "demolition_date": null,
      "demolition_year": null,
      "due_date": null,
      "funding": "CDBG",
      "introduced_date": "2026-09-09",
      "latitude": 30.4351225,
      "license": {
        "attribution": "City of Baton Rouge-Parish of East Baton Rouge",
        "name": "Public Domain",
        "url": "https://data.brla.gov/d/uu23-j77y"
      },
      "longitude": -91.1717265,
      "notes": null,
      "order_date": null,
      "order_number": null,
      "parcel_id": null,
      "parish_attorney_date": "2026-08-20",
      "property_size": 1200,
      "source_url": "https://data.brla.gov/resource/uu23-j77y.json?pk_picds_condemnations_id=1171",
      "stage": "CONDEMNED PROPERTIES",
      "state": "LA",
      "status": "CONDEMNED - OPEN",
      "updated_date": "2026-09-24",
      "utilities_disconnected": "NO",
      "zip": "70802"
    }
  ],
  "source_url": "https://data.brla.gov/resource/uu23-j77y.json?%24order=date_condemned+DESC+NULL+LAST%2C+pk_picds_condemnations_id+DESC%2C+id&%24limit=25"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of condemnation records returned in the current response page. |
| `next_cursor` | Pagination cursor to pass into the cursor parameter to fetch the next set of results. |
| `records[].case_id` | Identifier assigned to the blight case, often prefixed with 'BC-'. |
| `records[].condemnation_id` | Unique numeric identifier for the condemnation record in the parish tracking system. |
| `records[].status` | Current administrative status of the case, such as 'CONDEMNED - OPEN', 'DEMOLISHED', or 'RESCINDED'. |
| `records[].condemned_date` | Date the property was condemned, formatted as YYYY-MM-DD. |
| `records[].demolition_cost_usd` | Estimated demolition cost allocated for the property in US dollars. |
| `records[].stage` | Current workflow category or processing stage for the parcel within blight enforcement. |
| `records[].asbestos_testing` | Status of environmental asbestos inspection, such as 'READY FOR TESTING'. |
| `records[].utilities_disconnected` | Indicator ('YES' or 'NO') of whether utility services have been disconnected prior to demolition. |

### Notes

- Pagination is handled via next_cursor, which must be passed alongside original filter parameters to retrieve consecutive pages up to 100 rows per call.
- Date filters (condemned_since and condemned_until) require YYYY-MM-DD format, while updated_since accepts YYYY-MM-DD or full RFC 3339 timestamps for polling.
- When a condemnation is resolved via renovation or permitted rebuilding, verify associated building filings using [data-brla/building-permits-search-permits](building-permits-search-permits.md).
- Data comes from East Baton Rouge Parish open data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-brla/code-enforcement-search-code-cases.json`](../../../catalog/models/data-brla/code-enforcement-search-code-cases.json) · Store page: https://www.sandbase.ai/model/data-brla/code-enforcement-search-code-cases
