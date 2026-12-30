# California CSLB Find Contractors by Location API: pricing, parameters and code examples

`cslb-ca/find-contractors-by-location` · data API · California CSLB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/california-cslb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cslb-ca%2Ffind-contractors-by-location#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need licensed contractors of a given classification (B, C-10, C-53 ...) near a California ZIP code or in a city.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cslb-ca%2Ffind-contractors-by-location#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cslb-ca%2Ffind-contractors-by-location#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cslb-ca/find-contractors-by-location", "classification": "C-53"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cslb-ca/find-contractors-by-location', {'classification': 'C-53'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cslb-ca/find-contractors-by-location", {
  "classification": "C-53"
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
	result, err := c.Run(ctx, "cslb-ca/find-contractors-by-location", sandbase.Params{
		"classification": "C-53",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cslb-ca/find-contractors-by-location` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | California city name (at least 4 characters, as the form requires). Exactly one of zip_code or city.  |
| `zip_code` | string |  | Five-digit ZIP code. Exactly one of zip_code or city. Pattern: ^[0-9]{5}$.  |
| `classification` | string | yes | Classification option value of the form: A, B, B-2, C-10, C-53, C-61/D-35, ASB, HAZ ... (C53 and c-53 are normalised to C-53; a limited specialty given by its D number alone, D-21 or D21 as get_license prints it,…  |

## Details

The California CSLB Find Contractors by Location API retrieves currently licensed contractors holding a specified classification within a designated California ZIP code or city. It requires a contractor classification code along with exactly one location filter: a five-digit ZIP code or a city name. Responses return matching contractor records including business names, license numbers, registered addresses, and phone numbers.

### Use cases

- Finding licensed specialty trade contractors (such as C-53 Swimming Pool or C-10 Electrical) operating in a target ZIP code.
- Populating local service directories with verified CSLB license numbers and contact details.
- Verifying which active general building contractors (B) maintain their address of record in a specific city.
- Mapping competitive subcontractor availability by trade classification across California regions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cslb-ca/find-contractors-by-location" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"classification": "C-53", "zip_code": "93464"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | California city name (at least 4 characters, as the form requires). Exactly one of zip_code or city. |
| `classification` | string | Yes | Classification option value of the form: A, B, B-2, C-10, C-53, C-61/D-35, ASB, HAZ ... (C53 and c-53 are normalised to C-53; a limited specialty given by its D number alone, D-21 or D21 as get_license prints it, resolves to C-61/D-21). |
| `zip_code` | string | No | Five-digit ZIP code. Exactly one of zip_code or city. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "classification": {
    "code": "C-53",
    "name": "Swimming Pool"
  },
  "contractors": [
    {
      "address": "PO BOX 423",
      "business_name": "TURNER POOLS SERVICES",
      "city": "SOLVANG",
      "detail_url": "https://www.cslb.ca.gov/OnlineServices/CheckLicenseII/LicenseDetail.aspx?LicNum=1053788",
      "license_number": "1053788",
      "phone": "(805) 453-1205",
      "zip_code": "93464"
    }
  ],
  "count": 1,
  "data_current_as_of": "Data current as of 12/27/2026 11:15:10 PM",
  "observed_at_ms": 1798442111163,
  "query": {
    "city": null,
    "classification": "C-53",
    "zip_code": "93464"
  },
  "source_url": "https://www.cslb.ca.gov/OnlineServices/CheckLicenseII/ZipCodeSearch.aspx"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `classification.code` | The normalized CSLB license classification code (e.g., C-53). |
| `classification.name` | The official title associated with the trade classification (e.g., Swimming Pool). |
| `contractors[].license_number` | The contractor's official state license number as issued by the CSLB. |
| `contractors[].business_name` | The registered business or entity name on file for the license. |
| `contractors[].address` | The contractor's address of record, such as a street address or PO Box. |
| `contractors[].phone` | The primary contact telephone number for the contractor. |
| `contractors[].detail_url` | Direct URL to the contractor's public license detail record on the CSLB portal. |
| `count` | Total number of licensed contractors returned in the results list. |
| `data_current_as_of` | Date and time string indicating when the upstream CSLB database was last updated. |

### Notes

- Requests must include either 'zip_code' (5-digit string) or 'city' (string of at least 4 characters), but not both.
- Classification codes are normalized automatically; for example, 'c53' resolves to 'C-53', and limited specialty numbers like 'D-21' resolve to 'C-61/D-21'.
- Searches with zero matching contractors return a successful response with a 'count' of 0 and an empty 'contractors' list.
- To retrieve full bond details, insurance coverage, and personnel for any returned license, use [cslb-ca/get-license](get-license.md).
- Data comes from California CSLB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cslb-ca/find-contractors-by-location.json`](../../../catalog/models/cslb-ca/find-contractors-by-location.json) · Store page: https://www.sandbase.ai/model/cslb-ca/find-contractors-by-location
