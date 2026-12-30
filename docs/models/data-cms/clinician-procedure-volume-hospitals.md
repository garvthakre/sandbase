# CMS data.cms.gov Clinician Procedure Volume Hospitals API: pricing, parameters and code examples

`data-cms/clinician-procedure-volume-hospitals` · data API · CMS data.cms.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-data-cms-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cms%2Fclinician-procedure-volume-hospitals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Medicare-certified hospitals and their CMS overall star ratings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fclinician-procedure-volume-hospitals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fclinician-procedure-volume-hospitals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cms/clinician-procedure-volume-hospitals", "state": "MN"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cms/clinician-procedure-volume-hospitals', {'state': 'MN'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cms/clinician-procedure-volume-hospitals", {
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
	result, err := c.Run(ctx, "data-cms/clinician-procedure-volume-hospitals", sandbase.Params{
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

Same call via the path form: `POST /v1/api/data-cms/clinician-procedure-volume-hospitals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | City name, exact match, case-insensitive.  |
| `name` | string |  | Case-insensitive substring of the hospital name.  |
| `limit` | number |  | Results per page.  |
| `state` | string |  | Two-letter USPS state or territory code. Pattern: ^[A-Za-z]{2}$.  |
| `offset` | number |  | Results to skip; pass next_offset from the previous page.  |
| `zip_code` | string |  | Five-digit ZIP code, exact match. Pattern: ^[0-9]{5}$.  |
| `star_rating` | number |  | Only facilities with exactly this star rating.  |

## Details

This API searches CMS Care Compare Hospital General Information records and returns facility profiles, including CMS Overall Hospital Quality Star Ratings, emergency service availability, ownership structure, and facility identifiers. Queries require at least one geographic or identifying filter: state, city, zip_code, or facility name. Results are sorted by CMS Certification Number (CCN) and support offset-based pagination.

### Use cases

- Locate Medicare-certified acute care hospitals within a specific state or five-digit ZIP code.
- Filter regional facilities by their CMS Overall Hospital Quality Star Rating.
- Verify emergency care availability and hospital ownership types across a geographic market.
- Retrieve CMS Certification Numbers (CCNs) to query detailed measure groups using [data-cms/clinician-procedure-volume-hospital](clinician-procedure-volume-hospital.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cms/clinician-procedure-volume-hospitals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"state": "MN"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | City name, exact match, case-insensitive. |
| `limit` | number | No | Results per page. |
| `name` | string | No | Case-insensitive substring of the hospital name. |
| `offset` | number | No | Results to skip; pass next_offset from the previous page. |
| `star_rating` | number | No | Only facilities with exactly this star rating. |
| `state` | string | No | Two-letter USPS state or territory code. Pattern: ^[A-Za-z]{2}$. |
| `zip_code` | string | No | Five-digit ZIP code, exact match. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "limit": 25,
  "next_offset": 25,
  "offset": 0,
  "results": [
    {
      "address": "3300 OAKDALE NORTH",
      "ccn": "240001",
      "city": "ROBBINSDALE",
      "county": "HENNEPIN",
      "emergency_services": true,
      "hospital_type": "Acute Care Hospitals",
      "name": "NORTH MEMORIAL HEALTH HOSPITAL",
      "overall_rating": 1,
      "overall_rating_footnote": null,
      "ownership": "Voluntary non-profit - Private",
      "phone": "(763) 520-5200",
      "state": "MN",
      "zip_code": "55422"
    }
  ],
  "source_url": "https://data.cms.gov/provider-data/api/1/datastore/query/xubh-q36u/0?conditions%5B0%5D%5Bproperty%5D=state&conditions%5B0%5D%5Bvalue%5D=MN&sorts%5B0%5D%5Bpro...",
  "total": 136
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total number of facilities matching the filter criteria across all pages. |
| `next_offset` | The offset integer to supply in the subsequent request to retrieve the next page of results, or null when on the final page. |
| `results[].ccn` | The six-digit CMS Certification Number uniquely identifying the healthcare facility. |
| `results[].name` | The registered legal or operational name of the hospital. |
| `results[].hospital_type` | The category of hospital, such as Acute Care Hospitals or Critical Access Hospitals. |
| `results[].ownership` | The legal ownership and operating structure, such as Voluntary non-profit - Private or Government - Local. |
| `results[].emergency_services` | A boolean indicating whether the facility provides emergency department services. |
| `results[].overall_rating` | The CMS Overall Hospital Quality Star Rating represented as an integer from 1 to 5, or null if unrated. |
| `results[].overall_rating_footnote` | Footnote text or code explaining why an overall star rating is missing or qualified, or null if no footnote applies. |

### Notes

- At least one of `state` (two-letter code), `city`, `zip_code` (five digits), or `name` must be provided in the request.
- Queries with zero matching records return an empty `results` array with `total` set to 0.
- Pagination is handled using `limit` and `offset`, where `next_offset` from the response indicates the next offset value to query.
- For facility-specific clinical measure breakdowns using a hospital's CCN, use [data-cms/clinician-procedure-volume-hospital](clinician-procedure-volume-hospital.md).
- Data comes from CMS data.cms.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cms/clinician-procedure-volume-hospitals.json`](../../../catalog/models/data-cms/clinician-procedure-volume-hospitals.json) · Store page: https://www.sandbase.ai/model/data-cms/clinician-procedure-volume-hospitals
