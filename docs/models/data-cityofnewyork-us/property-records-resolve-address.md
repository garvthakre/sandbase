# NYC Open Data Property Records Resolve Address API: pricing, parameters and code examples

`data-cityofnewyork-us/property-records-resolve-address` · data API · NYC Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nyc-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cityofnewyork-us%2Fproperty-records-resolve-address#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

First step for any 'who owns / what was filed at <address>' question: turn the address into a BBL (for `property`, `acris_documents`) and a BIN (for `dob_permits`, `dob_violations`).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cityofnewyork-us%2Fproperty-records-resolve-address#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cityofnewyork-us%2Fproperty-records-resolve-address#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cityofnewyork-us/property-records-resolve-address", "address_param": "350 5th Avenue, Manhattan"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cityofnewyork-us/property-records-resolve-address', {'address_param': '350 5th Avenue, Manhattan'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cityofnewyork-us/property-records-resolve-address", {
  "address_param": "350 5th Avenue, Manhattan"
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
	result, err := c.Run(ctx, "data-cityofnewyork-us/property-records-resolve-address", sandbase.Params{
		"address_param": "350 5th Avenue, Manhattan",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cityofnewyork-us/property-records-resolve-address` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Candidate matches per page (1-10, default 5).  |
| `address_param` | string | yes | Street address, optionally with borough, city or ZIP: `350 5th Avenue, Manhattan`, `1 Centre St, New York, NY 10007`.  |

## Details

This API resolves free-text New York City addresses into standardized location records, geographic coordinates, and official city identifiers. It accepts a street address string along with an optional match limit and returns ranked candidate records from the Property Address Directory. The resulting Borough-Block-Lot (BBL) and Building Identification Number (BIN) values serve as keys for downstream property and building searches.

### Use cases

- Convert user-submitted street addresses into 10-digit BBL identifiers for deed and tax record lookups.
- Retrieve 7-digit BIN identifiers to inspect Department of Buildings filings, violations, and permits.
- Standardize free-text address entries into official street names, house numbers, and postal codes.
- Obtain latitude and longitude coordinates for map plotting and spatial queries within New York City.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cityofnewyork-us/property-records-resolve-address" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"address_param": "350 5th Avenue, Manhattan"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | Yes | Street address, optionally with borough, city or ZIP: `350 5th Avenue, Manhattan`, `1 Centre St, New York, NY 10007`. |
| `limit` | number | No | Candidate matches per page (1-10, default 5). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "matches": [
    {
      "accuracy": "point",
      "bbl": "1008350041",
      "bin": "1015862",
      "borough": "Manhattan",
      "confidence": 0.8,
      "gid": "nycpad:venue:88849",
      "house_number": "350",
      "label": "350 5 AVENUE, New York, NY, USA",
      "latitude": 40.748441,
      "layer": "venue",
      "locality": "New York",
      "longitude": -73.985656,
      "match_type": "fallback",
      "name": "350 5 AVENUE",
      "neighbourhood": "Midtown West",
      "pad_version": "26d",
      "postal_code": "10118",
      "street": "5 AVENUE"
    }
  ],
  "observed_at_ms": 1798441468953,
  "query": "350 5th Avenue, Manhattan",
  "source_url": "https://geosearch.planninglabs.nyc/v2/search?text=350+5th+Avenue%2C+Manhattan&size=5"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of address match candidates returned in the response. |
| `matches[].bbl` | Ten-digit Borough-Block-Lot parcel identifier used across city property records. |
| `matches[].bin` | Seven-digit Building Identification Number assigned by the Department of Buildings. |
| `matches[].borough` | Name of the borough where the candidate address is located. |
| `matches[].confidence` | Geocoder relevance score between 0.0 and 1.0, where higher values indicate closer matches. |
| `matches[].label` | Full standardized address string including house number, street, city, state, and country. |
| `matches[].latitude` | WGS84 latitude coordinate in decimal degrees. |
| `matches[].longitude` | WGS84 longitude coordinate in decimal degrees. |

### Notes

- The `limit` parameter controls the maximum candidate matches returned per query, accepting values from 1 to 10 (defaults to 5).
- Unmatched queries return an HTTP 200 response with `count: 0` and an empty `matches` list rather than an error status.
- Pass the returned `bbl` into [data-cityofnewyork-us/property-records-property](property-records-property.md) or [data-cityofnewyork-us/property-records-acris-documents](property-records-acris-documents.md) to fetch tax parcel data and recorded deeds.
- Pass the returned `bin` into [data-cityofnewyork-us/property-records-dob-permits](property-records-dob-permits.md) or [data-cityofnewyork-us/property-records-dob-violations](property-records-dob-violations.md) to inspect municipal construction and enforcement filings.
- Data comes from NYC Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cityofnewyork-us/property-records-resolve-address.json`](../../../catalog/models/data-cityofnewyork-us/property-records-resolve-address.json) · Store page: https://www.sandbase.ai/model/data-cityofnewyork-us/property-records-resolve-address
