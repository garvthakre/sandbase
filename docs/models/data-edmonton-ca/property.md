# City of Edmonton Open Data Property API: pricing, parameters and code examples

`data-edmonton-ca/property` · data API · City of Edmonton Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-edmonton-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-edmonton-ca%2Fproperty#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Assessed value, zoning, lot size or year built of an Edmonton property by address or tax roll account; listing assessments on a street or in a neighbourhood.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-edmonton-ca%2Fproperty#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-edmonton-ca%2Fproperty#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-edmonton-ca/property", "account_number": "3603008"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-edmonton-ca/property', {'account_number': '3603008'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-edmonton-ca/property", {
  "account_number": "3603008"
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
	result, err := c.Run(ctx, "data-edmonton-ca/property", sandbase.Params{
		"account_number": "3603008",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-edmonton-ca/property` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Records per page.  |
| `cursor` | string |  | Record offset to start from: the next_cursor of the previous page. Pattern: ^[0-9]{1,12}$.  |
| `street_name` | string |  | Case-insensitive substring of the street name, for example SIR WINSTON CHURCHILL or 90 STREET NW.  |
| `house_number` | string |  | House number, exact (case-insensitive), used with street_name.  |
| `neighbourhood` | string |  | Neighbourhood name, case-insensitive exact match, for example DOWNTOWN.  |
| `account_number` | string |  | Tax roll account number, for example 3603008. Pattern: ^ *[0-9]{1,12} *$.  |

## Details

This API returns City of Edmonton current-year property assessment data joined with physical parcel attributes such as zoning, lot dimensions, and construction year. Queries require a tax roll account number, or search terms by street name (with an optional house number) or neighbourhood name. Responses exclude property owner names.

### Use cases

- Look up the current assessed property value and tax class for a specific tax roll account number.
- List all property assessments, zoning codes, and lot sizes along a specific street.
- Retrieve building characteristics such as total gross area and year built for properties in a neighbourhood.
- Obtain municipal parcel coordinates and legal descriptions for Edmonton street addresses.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-edmonton-ca/property" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"account_number": "3603008"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `account_number` | string | No | Tax roll account number, for example 3603008. Pattern: ^ *[0-9]{1,12} *$. |
| `cursor` | string | No | Record offset to start from: the next_cursor of the previous page. Pattern: ^[0-9]{1,12}$. |
| `house_number` | string | No | House number, exact (case-insensitive), used with street_name. |
| `limit` | number | No | Records per page. |
| `neighbourhood` | string | No | Neighbourhood name, case-insensitive exact match, for example DOWNTOWN. |
| `street_name` | string | No | Case-insensitive substring of the street name, for example SIR WINSTON CHURCHILL or 90 STREET NW. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "data_last_modified": "Mon, 28 Dec 2026 09:17:19 GMT",
  "dataset_id": "q7d6-ambg",
  "dataset_url": "https://data.edmonton.ca/d/q7d6-ambg",
  "details_dataset_id": "dkk9-cj3x",
  "details_source_url": "https://data.edmonton.ca/resource/dkk9-cj3x.json?%24where=account_number+in+%28%273603008%27%29&%24order=account_number%2C+%3Aid&%24limit=2",
  "limit": 10,
  "next_cursor": null,
  "observed_at_ms": 1798476952393,
  "offset": 0,
  "properties": [
    {
      "account_number": "3603008",
      "address": "2 SIR WINSTON CHURCHILL SQUARE NW",
      "assessed_value": 44211500,
      "assessment_classes": [
        {
          "class": "COMMERCIAL",
          "percent": 100
        }
      ],
      "garage": false,
      "house_number": "2",
      "latitude": 53.54491483564406,
      "legal_description": "Plan: 4390NY  Block: A  Lot: 1",
      "longitude": -113.48853833296867,
      "lot_size": 2644.48,
      "neighbourhood": "DOWNTOWN",
      "neighbourhood_id": "1090",
      "street_name": "SIR WINSTON CHURCHILL SQUARE NW",
      "suite": null,
      "tax_class": "Non Residential",
      "total_gross_area": 7645.949,
      "ward": "O-day'min",
      "year_built": 2009,
      "zoning": "CCA"
    }
  ],
  "source_url": "https://data.edmonton.ca/resource/q7d6-ambg.json?%24where=account_number+%3D+%273603008%27&%24order=account_number%2C+%3Aid&%24limit=10"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `properties[].account_number` | Municipal tax roll account identifier as a numeric string. |
| `properties[].assessed_value` | Current-year assessed property value in Canadian dollars. |
| `properties[].tax_class` | General property tax category, such as Non Residential or Residential. |
| `properties[].assessment_classes[].class` | Assessment classification breakdown, such as COMMERCIAL or RESIDENTIAL. |
| `properties[].lot_size` | Parcel land area measured in square metres. |
| `properties[].total_gross_area` | Total gross building floor area measured in square metres. |
| `properties[].year_built` | Four-digit calendar year of construction completion. |
| `properties[].zoning` | Municipal land use zoning code, such as CCA. |
| `next_cursor` | Record offset token to pass into the cursor parameter for the next page, or null if no further records exist. |

### Notes

- Looking up an unknown account number returns a not_found error, while an address or neighbourhood search with no matches returns an empty properties array.
- Street name parameters accept case-insensitive substring matches, whereas house number and neighbourhood filters require exact case-insensitive matches.
- Pagination is controlled using the limit parameter and passing next_cursor into cursor.
- Prior-year assessment records are available in dataset qi6a-xuwt via [data-edmonton-ca/rows](rows.md).
- Data comes from City of Edmonton Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-edmonton-ca/property.json`](../../../catalog/models/data-edmonton-ca/property.json) · Store page: https://www.sandbase.ai/model/data-edmonton-ca/property
