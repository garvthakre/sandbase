# Los Angeles County Assessor Portal Search Parcels API: pricing, parameters and code examples

`portal-assessor-lacounty/search-parcels` · data API · Los Angeles County Assessor Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/los-angeles-county-assessor-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=portal-assessor-lacounty%2Fsearch-parcels#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the AIN(s) for a street address or a tract/lot legal description before calling the parcel detail and history functions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=portal-assessor-lacounty%2Fsearch-parcels#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=portal-assessor-lacounty%2Fsearch-parcels#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "portal-assessor-lacounty/search-parcels", "address_param": "500 W Temple St"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('portal-assessor-lacounty/search-parcels', {'address_param': '500 W Temple St'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("portal-assessor-lacounty/search-parcels", {
  "address_param": "500 W Temple St"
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
	result, err := c.Run(ctx, "portal-assessor-lacounty/search-parcels", sandbase.Params{
		"address_param": "500 W Temple St",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/portal-assessor-lacounty/search-parcels` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum rows to return (1-501). Default 50.  |
| `address_param` | string |  | Situs street address or fragment, e.g. `500 W Temple St` or `251 E Avenue K 6 Lancaster`. Exactly one of `address` or `legal_description` is required.  |
| `include_unmatched` | boolean |  | When true, return the upstream relevance-ranked rows (up to `limit`) whether or not they match the query tokens; each row carries `matches_query`. Default false: only matching rows.  |
| `legal_description` | string |  | Legal description text, e.g. `TRACT # 6809 LOT 12`. Exactly one of `address` or `legal_description` is required.  |

## Details

This API searches Los Angeles County parcels by situs address or legal description and returns matching parcel records with their Assessor Identification Numbers (AIN) and Assessor Parcel Numbers (APN). It requires either an address or a legal description query parameter. By default, results are filtered to ensure all alphanumeric tokens from the query appear in the parcel details.

### Use cases

- Look up the AIN for a specific street address before querying detailed property records.
- Identify parcel identifiers using subdivision tract and lot legal description text.
- Inspect multiple parcels or commercial lease interests located at a single complex or street address.
- Retrieve unfiltered relevance-ranked assessor search results by toggling the unmatched row flag.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/portal-assessor-lacounty/search-parcels" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"address_param": "500 W Temple St"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Situs street address or fragment, e.g. `500 W Temple St` or `251 E Avenue K 6 Lancaster`. Exactly one of `address` or `legal_description` is required. |
| `include_unmatched` | boolean | No | When true, return the upstream relevance-ranked rows (up to `limit`) whether or not they match the query tokens; each row carries `matches_query`. Default false: only matching rows. |
| `legal_description` | string | No | Legal description text, e.g. `TRACT # 6809 LOT 12`. Exactly one of `address` or `legal_description` is required. |
| `limit` | number | No | Maximum rows to return (1-501). Default 50. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 8,
  "matched_count": 8,
  "observed_at_ms": 1798476779357,
  "parcels": [
    {
      "ain": "8940365501",
      "apn": "8940-365-501",
      "legal_description": "POSS INT DESC AS FOOD CONCESSION AT HALL OF ADMINISTRATION 500 W TEMPLE ST LEASED FROM LOS ANGELES COUNTY 5161 004 909",
      "matches_query": true,
      "portal_url": "https://portal.assessor.lacounty.gov/parceldetail/8940365501",
      "situs_city": "LOS ANGELES CA",
      "situs_street": "500 W TEMPLE ST",
      "situs_zip": "90012-0000"
    }
  ],
  "query": {
    "mode": "address",
    "text": "500 W Temple St",
    "tokens": [
      "500"
    ]
  },
  "source_url": "https://portal.assessor.lacounty.gov/api/search?search=500+W+Temple+St",
  "truncated": false,
  "upstream_row_count": 501,
  "upstream_total_count": 501
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of parcel records returned in the response array. |
| `matched_count` | The number of returned parcels that strictly match all alphanumeric tokens in the query. |
| `parcels[].ain` | The 10-digit unhyphenated Assessor's Identification Number identifying the parcel. |
| `parcels[].apn` | The hyphenated Assessor Parcel Number format. |
| `parcels[].legal_description` | The official recorded legal description text for the parcel. |
| `parcels[].matches_query` | A boolean indicating whether the parcel meets all token matching criteria for the search query. |
| `parcels[].portal_url` | Direct URL to view the parcel details on the Los Angeles County Assessor portal. |
| `parcels[].situs_street` | The street address where the parcel is physically situated. |
| `query.tokens[]` | The normalized list of alphanumeric query tokens used to evaluate parcel matches. |
| `upstream_row_count` | The raw number of candidate rows evaluated from the upstream search index before filtering. |

### Notes

- Exactly one of `address_param` or `legal_description` must be provided in the request.
- A response with zero matching parcels is a standard result indicating no parcel met all query tokens, not an error.
- Owner names are not included in search results as the county portal does not publish them.
- Once you obtain an AIN, use [portal-assessor-lacounty/get-parcel](get-parcel.md) or [portal-assessor-lacounty/get-parcel-assessment-history](get-parcel-assessment-history.md) to inspect property values and characteristics.
- Data comes from Los Angeles County Assessor Portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/portal-assessor-lacounty/search-parcels.json`](../../../catalog/models/portal-assessor-lacounty/search-parcels.json) · Store page: https://www.sandbase.ai/model/portal-assessor-lacounty/search-parcels
