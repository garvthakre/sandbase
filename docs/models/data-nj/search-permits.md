# NJ Construction Permit Data Search Permits API: pricing, parameters and code examples

`data-nj/search-permits` · data API · NJ Construction Permit Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nj-construction-permit-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-nj%2Fsearch-permits#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for permits in a New Jersey town or on a parcel, new construction or demolition activity, or to poll for what changed: pass updated_since (the last day you checked) with sort updated_desc, since DCA adds and…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-nj%2Fsearch-permits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-nj%2Fsearch-permits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-nj/search-permits"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-nj/search-permits', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-nj/search-permits", {});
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
	result, err := c.Run(ctx, "data-nj/search-permits", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-nj/search-permits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lot` | string |  | Tax lot (16.01) in any spelling the town reports (16.01, 16 01, 00016.01, 0001601); combine with block.  |
| `comu` | string |  | DCA municipality code (0905 is Hoboken), from municipalities or a record's jurisdiction.comu. Pattern: ^[0-9]{4}$.  |
| `sort` | string |  | issued_desc: newest permit date first; updated_desc: most recently processed by DCA first; valuation_desc: largest construction cost first.  |
| `block` | string |  | Tax block (123, 285.11) in any spelling the town reports (285.11, 285 11, 00285.11); combine with municipality or comu.  |
| `limit` | number |  | Rows per page.  |
| `county` | string |  | One of the 21 NJ counties, with or without County (Hudson, Cape May County).  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$.  |
| `status` | string |  | Case-insensitive substring over status: permit (open permits), certificate (any certificate issued), occupancy (CO, TCO, CCO), approval.  |
| `parcel_id` | string |  | NJ PAMS_PIN <treasury code>_<block>_<lot> as in records' parcel_id (0905_123_16.01); a trailing qualifier is ignored. Block and lot match every spelling towns report (16.01, 16 01, 00016.01, 0001601). Pattern:…  |
| `use_group` | string |  | IBC use group code (R-2, R-5, B, M) or a substring of its description (multiple family, mercantile).  |
| `permit_type` | string |  | Case-insensitive substring over permit type (New, Addition, Alteration, Demolition), use group description and Census item description: new, demolition, single-family, 5+ family.  |
| `issued_since` | string |  | Only permits dated on or after this day (permitdate), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Only permits dated on or before this day (permitdate), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `municipality` | string |  | Case-insensitive substring of the municipality name as DCA writes it (Hoboken, Washington Twp). Names repeat across counties; add county or use comu.  |
| `min_valuation` | number |  | Only permits whose construction cost (constcost) is at least this many USD.  |
| `updated_since` | string |  | YYYY-MM-DD or RFC 3339 timestamp: only records DCA processed on or after that day (processdate, the date a monthly load added or updated the record). Socrata's :updated_at is not used because the portal reloads the…  |

## Details

This API searches New Jersey Department of Community Affairs construction permit records by municipality, county, tax parcel identifier, permit type, status, or date range. It returns permit details including valuation, classification, issue date, and local jurisdiction codes, but does not provide street addresses or contractor names. Queries can be filtered by tax block and lot, minimum construction valuation, or state processing dates.

### Use cases

- Track new construction and demolition activity across specific New Jersey municipalities or counties.
- Monitor building permit filings and property alterations on a specific tax parcel using block and lot numbers.
- Poll monthly updates for newly processed permits by filtering with updated_since and sorting by updated_desc.
- Identify high-value commercial or residential construction projects exceeding a designated minimum valuation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-nj/search-permits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `block` | string | No | Tax block (123, 285.11) in any spelling the town reports (285.11, 285  11, 00285.11); combine with municipality or comu. |
| `comu` | string | No | DCA municipality code (0905 is Hoboken), from municipalities or a record's jurisdiction.comu. Pattern: ^[0-9]{4}$. |
| `county` | string | No | One of the 21 NJ counties, with or without County (Hudson, Cape May County). |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$. |
| `issued_since` | string | No | Only permits dated on or after this day (permitdate), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Only permits dated on or before this day (permitdate), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Rows per page. |
| `lot` | string | No | Tax lot (16.01) in any spelling the town reports (16.01, 16  01, 00016.01, 0001601); combine with block. |
| `min_valuation` | number | No | Only permits whose construction cost (constcost) is at least this many USD. |
| `municipality` | string | No | Case-insensitive substring of the municipality name as DCA writes it (Hoboken, Washington Twp). Names repeat across counties; add county or use comu. |
| `parcel_id` | string | No | NJ PAMS_PIN <treasury code>_<block>_<lot> as in records' parcel_id (0905_123_16.01); a trailing qualifier is ignored. Block and lot match every spelling towns report (16.01, 16  01, 00016.01, 0001601). Pattern: ^[0-9]{4}_[^_]+_[^_]+(_[^_]+)?$. |
| `permit_type` | string | No | Case-insensitive substring over permit type (New, Addition, Alteration, Demolition), use group description and Census item description: new, demolition, single-family, 5+ family. |
| `sort` | string | No | issued_desc: newest permit date first; updated_desc: most recently processed by DCA first; valuation_desc: largest construction cost first. |
| `status` | string | No | Case-insensitive substring over status: permit (open permits), certificate (any certificate issued), occupancy (CO, TCO, CCO), approval. |
| `updated_since` | string | No | YYYY-MM-DD or RFC 3339 timestamp: only records DCA processed on or after that day (processdate, the date a monthly load added or updated the record). Socrata's :updated_at is not used because the portal reloads the whole dataset and stamps every row alike. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}([Tt ][0-9]{2}:[0-9]{2}:[0-9]{2}(\.[0-9]+)?([Zz]/[+-][0-9]{2}:[0-9]{2}))?$. |
| `use_group` | string | No | IBC use group code (R-2, R-5, B, M) or a substring of its description (multiple family, mercantile). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "w9se-dmra",
    "name": "NJ Construction Permit Data",
    "portal": "data.nj.gov",
    "updated_at": "2026-12-16T02:59:24Z",
    "url": "https://data.nj.gov/d/w9se-dmra"
  },
  "jurisdiction": {
    "county": null,
    "name": "New Jersey",
    "state": "NJ"
  },
  "license": {
    "attribution": "New Jersey Department of Community Affairs - Division of Codes & Standards",
    "name": "Public Domain",
    "url": "https://data.nj.gov/d/w9se-dmra"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473776299,
  "records": [
    {
      "address": null,
      "applied_date": null,
      "city": "GLEN ROCK",
      "completed_date": null,
      "contractors": [],
      "description": null,
      "expires_date": null,
      "housing_units": 0,
      "issued_date": "2026-12-07",
      "jurisdiction": {
        "comu": "0222",
        "county": "BERGEN",
        "name": "GLEN ROCK",
        "state": "NJ",
        "treasury_code": "0222",
        "type": "BOROUGH"
      },
      "latitude": null,
      "license": {
        "attribution": "New Jersey Department of Community Affairs - Division of Codes & Standards",
        "name": "Public Domain",
        "url": "https://data.nj.gov/d/w9se-dmra"
      },
      "longitude": null,
      "parcel_id": "0222_162_2",
      "permit_class": "R-5 International Residential Code",
      "permit_number": "26-1015",
      "permit_type": "Alteration",
      "record_key": "022210006579",
      "source_url": "https://data.nj.gov/resource/w9se-dmra.json?pk=022210006579",
      "square_feet": 0,
      "state": "NJ",
      "status": "Permit",
      "valuation_usd": 500,
      "work_class": "Out of Scope OTHER",
      "zip": null
    }
  ],
  "source_url": "https://data.nj.gov/resource/w9se-dmra.json?%24where=permitdate+%3C%3D+processdate&%24order=permitdate+DESC%2C+pk&%24limit=25"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of permit records returned in the current page. |
| `next_cursor` | An integer token to supply as the cursor parameter to fetch the next page of results. |
| `records[].record_key` | The unique primary key identifying the permit record, usable with the get-permit endpoint. |
| `records[].permit_number` | The local permit identifier assigned by the municipality. |
| `records[].issued_date` | The date the permit was issued in YYYY-MM-DD format. |
| `records[].parcel_id` | The NJ PAMS_PIN formatted as treasurycode_block_lot. |
| `records[].valuation_usd` | The estimated construction cost declared on the permit in US dollars. |
| `records[].permit_type` | The category of work authorized, such as New, Addition, Alteration, or Demolition. |
| `records[].jurisdiction.comu` | The four-digit New Jersey Department of Community Affairs municipality code. |

### Notes

- Because street address searching is unavailable, queries for specific properties must use parcel_id or block combined with lot and comu.
- Town names can be repeated across different counties; use [data-nj/municipalities](municipalities.md) to look up the unique four-digit comu code first.
- Pagination is handled using cursor, passing the value received in next_cursor alongside the original query filters.
- Individual permit records can be retrieved by their record_key using [data-nj/get-permit](get-permit.md).
- Data comes from NJ Construction Permit Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-nj/search-permits.json`](../../../catalog/models/data-nj/search-permits.json) · Store page: https://www.sandbase.ai/model/data-nj/search-permits
