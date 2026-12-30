# CMS data.cms.gov Clinician Procedure Volume Home Health Agencies API: pricing, parameters and code examples

`data-cms/clinician-procedure-volume-home-health-agencies` · data API · CMS data.cms.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-data-cms-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cms%2Fclinician-procedure-volume-home-health-agencies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Medicare-certified home health agencies and their CMS quality star ratings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fclinician-procedure-volume-home-health-agencies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fclinician-procedure-volume-home-health-agencies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cms/clinician-procedure-volume-home-health-agencies", "state": "MN"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cms/clinician-procedure-volume-home-health-agencies', {'state': 'MN'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cms/clinician-procedure-volume-home-health-agencies", {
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
	result, err := c.Run(ctx, "data-cms/clinician-procedure-volume-home-health-agencies", sandbase.Params{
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

Same call via the path form: `POST /v1/api/data-cms/clinician-procedure-volume-home-health-agencies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | City name, exact match, case-insensitive.  |
| `name` | string |  | Case-insensitive substring of the home health agency name.  |
| `limit` | number |  | Results per page.  |
| `state` | string |  | Two-letter USPS state or territory code. Pattern: ^[A-Za-z]{2}$.  |
| `offset` | number |  | Results to skip; pass next_offset from the previous page.  |
| `zip_code` | string |  | Five-digit ZIP code, exact match. Pattern: ^[0-9]{5}$.  |
| `star_rating` | number |  | Only agencies with exactly this star rating (half stars allowed).  |

## Details

This API searches Medicare-certified home health agencies from CMS Home Health Care Compare. Queries require at least one location or name filter, including state, city, zip_code, or name, with optional filtering by star rating. Responses return the agency's CMS Certification Number (CCN), address, ownership type, certification date, and quality of patient care star rating.

### Use cases

- Locate Medicare-certified home health agencies operating within a specific state or ZIP code.
- Filter regional agencies that meet an exact quality of patient care star rating threshold.
- Look up a provider's CMS Certification Number (CCN) using a partial agency name.
- Audit provider ownership types and original Medicare certification dates across local markets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cms/clinician-procedure-volume-home-health-agencies" \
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
| `name` | string | No | Case-insensitive substring of the home health agency name. |
| `offset` | number | No | Results to skip; pass next_offset from the previous page. |
| `star_rating` | number | No | Only agencies with exactly this star rating (half stars allowed). |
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
      "address": "8590 EDINBURGH CENTER DRIVE",
      "ccn": "247001",
      "certification_date": "1994-01-27",
      "city": "BROOKLYN PARK",
      "name": "HENNEPIN HOME HEALTH CARE INC",
      "ownership": "PROPRIETARY",
      "phone": "7634255959",
      "star_rating": null,
      "star_rating_footnote": "The number of patient episodes for this measure is too small to report.",
      "state": "MN",
      "zip_code": "55443"
    }
  ],
  "source_url": "https://data.cms.gov/provider-data/api/1/datastore/query/6jpm-sxkc/0?conditions%5B0%5D%5Bproperty%5D=state&conditions%5B0%5D%5Bvalue%5D=MN&sorts%5B0%5D%5Bpro...",
  "total": 138
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total count of home health agencies matching the query criteria. |
| `next_offset` | Pagination index to pass into the offset parameter for the next page of results, or null if no further records exist. |
| `results[].ccn` | Six-digit CMS Certification Number uniquely identifying the home health agency. |
| `results[].name` | Legal or operating name of the home health agency. |
| `results[].ownership` | Operating structure of the facility, such as PROPRIETARY or GOVERNMENT OPERATED. |
| `results[].certification_date` | Date the agency was certified for Medicare participation, formatted as YYYY-MM-DD. |
| `results[].star_rating` | Overall quality of patient care rating in half-star increments up to 5.0, or null if unrated. |
| `results[].star_rating_footnote` | CMS explanation provided when a star rating is not reported or cannot be calculated. |
| `results[].phone` | Ten-digit primary contact telephone number with area code and no punctuation. |

### Notes

- Requests must include at least one of state, city, zip_code, or name.
- Results are ordered by CCN and paginated using offset and limit parameters.
- Queries that match zero agencies return an empty results array with total set to 0.
- To look up clinical measures and specific services offered by an agency, use [data-cms/clinician-procedure-volume-home-health-agency](clinician-procedure-volume-home-health-agency.md) with the agency's CCN.
- Data comes from CMS data.cms.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cms/clinician-procedure-volume-home-health-agencies.json`](../../../catalog/models/data-cms/clinician-procedure-volume-home-health-agencies.json) · Store page: https://www.sandbase.ai/model/data-cms/clinician-procedure-volume-home-health-agencies
