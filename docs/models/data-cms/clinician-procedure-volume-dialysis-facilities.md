# CMS data.cms.gov Clinician Procedure Volume Dialysis Facilities API: pricing, parameters and code examples

`data-cms/clinician-procedure-volume-dialysis-facilities` · data API · CMS data.cms.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-data-cms-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cms%2Fclinician-procedure-volume-dialysis-facilities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Medicare-certified dialysis facilities and their CMS star ratings and modalities.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fclinician-procedure-volume-dialysis-facilities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fclinician-procedure-volume-dialysis-facilities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cms/clinician-procedure-volume-dialysis-facilities", "city": "ROCHESTER", "state": "MN"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cms/clinician-procedure-volume-dialysis-facilities', {'city': 'ROCHESTER', 'state': 'MN'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cms/clinician-procedure-volume-dialysis-facilities", {
  "city": "ROCHESTER",
  "state": "MN"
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
	result, err := c.Run(ctx, "data-cms/clinician-procedure-volume-dialysis-facilities", sandbase.Params{
		"city": "ROCHESTER",
		"state": "MN",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cms/clinician-procedure-volume-dialysis-facilities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | City name, exact match, case-insensitive.  |
| `name` | string |  | Case-insensitive substring of the dialysis facility name.  |
| `limit` | number |  | Results per page.  |
| `state` | string |  | Two-letter USPS state or territory code. Pattern: ^[A-Za-z]{2}$.  |
| `offset` | number |  | Results to skip; pass next_offset from the previous page.  |
| `zip_code` | string |  | Five-digit ZIP code, exact match. Pattern: ^[0-9]{5}$.  |
| `star_rating` | number |  | Only facilities with exactly this star rating.  |

## Details

This API searches CMS Dialysis Facility Care Compare records and returns provider profiles including CMS Certification Numbers (CCN), addresses, station counts, chain affiliations, and star ratings. It also details specific dialysis modalities supported, such as home hemodialysis training, in-center hemodialysis, and peritoneal dialysis. Requests require at least one geographic or identifying filter: state, city, zip_code, or name.

### Use cases

- Locate Medicare-certified dialysis facilities within a specific city or ZIP code.
- Filter local dialysis centers by their official CMS five-star quality rating.
- Identify facilities that offer specific services such as home hemodialysis training or peritoneal dialysis.
- Map dialysis center availability across chain organizations, ownership types, and ESRD networks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cms/clinician-procedure-volume-dialysis-facilities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"city": "ROCHESTER", "state": "MN"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | City name, exact match, case-insensitive. |
| `limit` | number | No | Results per page. |
| `name` | string | No | Case-insensitive substring of the dialysis facility name. |
| `offset` | number | No | Results to skip; pass next_offset from the previous page. |
| `star_rating` | number | No | Only facilities with exactly this star rating. |
| `state` | string | No | Two-letter USPS state or territory code. Pattern: ^[A-Za-z]{2}$. |
| `zip_code` | string | No | Five-digit ZIP code, exact match. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "limit": 25,
  "next_offset": null,
  "offset": 0,
  "results": [
    {
      "address": "201 W CENTER ST, EI-1G",
      "address_line_2": null,
      "ccn": "242309",
      "chain_organization": "Mayo Clinic Dialysis",
      "city": "ROCHESTER",
      "county": "Olmsted",
      "late_shift": false,
      "name": "MAYO DIALYSIS ROCHESTER METHODIST HOSP",
      "network": 11,
      "offers_home_hemodialysis_training": true,
      "offers_in_center_hemodialysis": true,
      "offers_peritoneal_dialysis": true,
      "ownership": "Non-profit",
      "phone": "(507) 266-8733",
      "star_rating": 2,
      "state": "MN",
      "stations": 39,
      "zip_code": "55905"
    }
  ],
  "source_url": "https://data.cms.gov/provider-data/api/1/datastore/query/23ew-n7w9/0?conditions%5B0%5D%5Bproperty%5D=state&conditions%5B0%5D%5Bvalue%5D=MN&conditions%5B1%5D%...",
  "total": 4
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].ccn` | The facility's unique 6-digit CMS Certification Number. |
| `results[].name` | The legal or operating name of the dialysis facility. |
| `results[].chain_organization` | The dialysis corporate chain or health system network managing the facility. |
| `results[].star_rating` | The overall CMS quality star rating from 1 to 5, or null if unrated. |
| `results[].stations` | The total number of operational dialysis treatment stations at the location. |
| `results[].offers_home_hemodialysis_training` | A boolean indicating whether the facility provides training for home hemodialysis. |
| `results[].offers_in_center_hemodialysis` | A boolean indicating whether standard in-center hemodialysis treatments are provided. |
| `results[].offers_peritoneal_dialysis` | A boolean indicating whether peritoneal dialysis care is offered. |
| `results[].ownership` | The operating business structure, such as Profit or Non-profit. |
| `total` | The total number of facilities matching the search criteria across all pages. |

### Notes

- Queries require at least one of the following parameters: state (two-letter code), city, zip_code (5 digits), or name.
- Pagination is managed through limit and offset parameters; pass next_offset from the response to fetch the next page.
- When a search query finds no matching facilities, the API returns an empty results array rather than an error.
- To retrieve standardized clinical outcomes and measures for a specific center using its CCN, use the [data-cms/clinician-procedure-volume-dialysis-facility](clinician-procedure-volume-dialysis-facility.md) API.
- Data comes from CMS data.cms.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cms/clinician-procedure-volume-dialysis-facilities.json`](../../../catalog/models/data-cms/clinician-procedure-volume-dialysis-facilities.json) · Store page: https://www.sandbase.ai/model/data-cms/clinician-procedure-volume-dialysis-facilities
