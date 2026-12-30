# NJ Construction Permit Data Municipalities API: pricing, parameters and code examples

`data-nj/municipalities` · data API · NJ Construction Permit Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nj-construction-permit-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-nj%2Fmunicipalities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use first when a town name is ambiguous (six municipalities contain Washington) or to get comu for search_permits; also to rank or compare towns by permit activity in a period, or to check whether a town still reports.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-nj%2Fmunicipalities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-nj%2Fmunicipalities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-nj/municipalities", "comu": "0905"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-nj/municipalities', {'comu': '0905'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-nj/municipalities", {
  "comu": "0905"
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
	result, err := c.Run(ctx, "data-nj/municipalities", sandbase.Params{
		"comu": "0905",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-nj/municipalities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `comu` | string |  | DCA municipality code (0905 is Hoboken), from municipalities or a record's jurisdiction.comu. Pattern: ^[0-9]{4}$.  |
| `name` | string |  | Case-insensitive substring of the municipality name (hoboken, washington).  |
| `sort` | string |  | Order of municipalities.  |
| `limit` | number |  | Rows per page.  |
| `county` | string |  | One of the 21 NJ counties, with or without County (Hudson, Cape May County).  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$.  |
| `issued_since` | string |  | Count only permits dated on or after this day, YYYY-MM-DD. Omit for the whole dataset (about five years). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Count only permits dated on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `treasury_code` | string |  | Treasury (MOD-IV) municipality code, the first part of a PAMS_PIN parcel id. Pattern: ^[0-9]{4}$.  |

## Details

This API resolves New Jersey municipalities to their Department of Community Affairs (DCA) and Treasury (MOD-IV) codes, geographic metadata, and aggregated permit activity metrics. It accepts lookup filters such as town name substrings, county names, DCA codes, or Treasury codes, along with optional date ranges to constrain permit aggregates. When no municipality identifiers are provided, it returns all reporting municipalities matching the date criteria.

### Use cases

- Look up the 4-digit DCA municipality code (comu) needed to run filtered queries in data-nj/search-permits.
- Differentiate between municipalities with identical or overlapping names across different counties, such as multiple Washingtons.
- Rank or compare New Jersey municipalities by total permit volume, net housing units, or construction valuation within a specific timeframe.
- Audit municipal compliance to identify towns that have stopped reporting permit updates by checking the last processed date.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-nj/municipalities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"comu": "0905"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `comu` | string | No | DCA municipality code (0905 is Hoboken), from municipalities or a record's jurisdiction.comu. Pattern: ^[0-9]{4}$. |
| `county` | string | No | One of the 21 NJ counties, with or without County (Hudson, Cape May County). |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$. |
| `issued_since` | string | No | Count only permits dated on or after this day, YYYY-MM-DD. Omit for the whole dataset (about five years). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Count only permits dated on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Rows per page. |
| `name` | string | No | Case-insensitive substring of the municipality name (hoboken, washington). |
| `sort` | string | No | Order of municipalities. |
| `treasury_code` | string | No | Treasury (MOD-IV) municipality code, the first part of a PAMS_PIN parcel id. Pattern: ^[0-9]{4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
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
  "municipalities": [
    {
      "comu": "0905",
      "county": "HUDSON",
      "demolition_permits": 36,
      "housing_units": 142,
      "last_permit_date": "2026-12-04",
      "last_processed_date": "2026-12-07",
      "license": {
        "attribution": "New Jersey Department of Community Affairs - Division of Codes & Standards",
        "name": "Public Domain",
        "url": "https://data.nj.gov/d/w9se-dmra"
      },
      "name": "HOBOKEN",
      "new_construction_permits": 104,
      "permits": 8093,
      "source_url": "https://data.nj.gov/resource/w9se-dmra.json?comu=0905",
      "state": "NJ",
      "treasury_code": "0905",
      "type": "CITY",
      "valuation_usd": 1337885247
    }
  ],
  "next_cursor": null,
  "observed_at_ms": 1798476946007,
  "source_url": "https://data.nj.gov/resource/w9se-dmra.json?%24select=comu%2Ctreasurycode%2Cmuniname%2Cmunitype%2Ccounty%2Ccount%28*%29+AS+permits%2Csum%28case%28permittype+...",
  "window": {
    "issued_since": null,
    "issued_until": null
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of municipality records returned in the current response page. |
| `municipalities[].comu` | The 4-digit NJ Department of Community Affairs municipality code as a numeric string. |
| `municipalities[].treasury_code` | The 4-digit NJ Treasury (MOD-IV) municipality code used at the start of parcel identifiers. |
| `municipalities[].name` | The uppercase official name of the municipality. |
| `municipalities[].permits` | The total number of permit records logged by the municipality during the queried time window. |
| `municipalities[].housing_units` | The net change in residential housing units recorded across all issued permits in the queried window. |
| `municipalities[].valuation_usd` | The total estimated construction cost declared across permits in US dollars. |
| `municipalities[].last_permit_date` | The most recent permit issuance date recorded in the dataset for this municipality, formatted as YYYY-MM-DD. |
| `municipalities[].last_processed_date` | The date the Department of Community Affairs last processed a data submission from this municipality, formatted as YYYY-MM-DD. |
| `next_cursor` | An opaque numeric string cursor passed to retrieve the next page of results, or null when on the last page. |

### Notes

- Use the returned `comu` code to filter individual construction permits in [data-nj/search-permits](search-permits.md).
- Codes (`comu` and `treasury_code`) must be formatted as exact 4-digit strings (for example, `0905`).
- Municipalities with zero issued permits during the specified `issued_since` and `issued_until` window are excluded from the results.
- Certain jurisdictions (including Andover Borough, Lakehurst, National Park, Pine Beach, Victory Gardens, Walpack, Winfield, and Lower Alloways Creek) never submit reporting data to the DCA.
- Data comes from NJ Construction Permit Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-nj/municipalities.json`](../../../catalog/models/data-nj/municipalities.json) · Store page: https://www.sandbase.ai/model/data-nj/municipalities
