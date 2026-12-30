# FFIEC HMDA Data Browser Filers API: pricing, parameters and code examples

`ffiec-cfpb/filers` · data API · FFIEC HMDA Data Browser · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ffiec-hmda-data-browser.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ffiec-cfpb%2Ffilers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who the lenders in a segment are, and how many records each contributes; the LEIs feed the `lei` selector of records_list, source_status and aggregations.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ffiec-cfpb%2Ffilers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ffiec-cfpb%2Ffilers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ffiec-cfpb/filers", "year": "2024"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ffiec-cfpb/filers', {'year': '2024'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ffiec-cfpb/filers", {
  "year": "2024"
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
	result, err := c.Run(ctx, "ffiec-cfpb/filers", sandbase.Params{
		"year": "2024",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ffiec-cfpb/filers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | string | yes | HMDA activity year. The Data Browser serves 2018 onward (prod-config dataBrowserYears); one year per call.  |
| `msamd` | string |  | Five-digit MSA/MD code (`msamds` parameter; CSV column derived_msa-md), e.g. 16984. Pattern: ^[0-9]{5}$.  |
| `state` | string |  | Two-letter USPS state or territory code as the API's `states` parameter takes it (WY, CA, PR, GU, VI, AS, MP, DC). Pattern: ^[A-Za-z]{2}$.  |
| `county` | string |  | Five-digit county FIPS code (`counties` parameter; CSV column county_code), e.g. 56021. Pattern: ^[0-9]{5}$.  |
| `min_count` | number |  | Keep only institutions with at least this many records in the segment. Default: all.  |

## Details

This API returns the list of financial institutions that submitted Home Mortgage Disclosure Act (HMDA) records for a given activity year. Users can query filers nationwide or narrow the results by state, county, or MSA/MD, with optional thresholds on minimum record counts.

### Use cases

- Identify the largest mortgage lenders by record volume within a specific county or metropolitan area.
- Collect Legal Entity Identifiers (LEIs) to supply as query filters for the records-list endpoint.
- Filter out low-volume institutions to focus market share analysis on active mortgage lenders.
- Verify whether a specific lending institution reported HMDA activity in a target year.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ffiec-cfpb/filers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"year": "2024"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `county` | string | No | Five-digit county FIPS code (`counties` parameter; CSV column county_code), e.g. 56021. Pattern: ^[0-9]{5}$. |
| `min_count` | number | No | Keep only institutions with at least this many records in the segment. Default: all. |
| `msamd` | string | No | Five-digit MSA/MD code (`msamds` parameter; CSV column derived_msa-md), e.g. 16984. Pattern: ^[0-9]{5}$. |
| `state` | string | No | Two-letter USPS state or territory code as the API's `states` parameter takes it (WY, CA, PR, GU, VI, AS, MP, DC). Pattern: ^[A-Za-z]{2}$. |
| `year` | string | Yes | HMDA activity year. The Data Browser serves 2018 onward (prod-config dataBrowserYears); one year per call. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 4926,
  "geography_kind": "nationwide",
  "geography_value": null,
  "institutions": [
    {
      "lei": "549300FGXN1K3HLB1R50",
      "name": "Rocket Mortgage, LLC",
      "period": "2024",
      "record_count": 553854
    }
  ],
  "min_count": null,
  "observed_at_ms": 1798473696338,
  "query_url": "https://ffiec.cfpb.gov/v2/data-browser-api/view/filers?years=2024",
  "retrieved_at": "2026-12-28T16:01:36Z",
  "source_url": "https://ffiec.cfpb.gov/data-browser/data/2024?category=nationwide&items=",
  "total_institutions": 4926,
  "year": "2024"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of institutions returned in the response after applying any filters. |
| `geography_kind` | The geographic scope of the query, such as nationwide, state, county, or msamd. |
| `institutions[].lei` | The 20-character Legal Entity Identifier of the filing institution. |
| `institutions[].name` | The legal name of the financial institution as reported in HMDA filings. |
| `institutions[].period` | The activity year associated with the filing records as a four-digit string. |
| `institutions[].record_count` | The total number of HMDA records submitted by the institution for the given year and geography. |
| `total_institutions` | The total count of institutions filing within the specified segment prior to filtering. |
| `year` | The four-digit HMDA activity year requested in the query. |

### Notes

- Data is available starting from activity year 2018 onward, accepting one year per request.
- Geography parameters are mutually exclusive; supply only one of state (two-letter code), county (5-digit FIPS), or msamd (5-digit code).
- Extracted LEIs can be used directly in the `lei` filter of [ffiec-cfpb/records-list](records-list.md) and [ffiec-cfpb/aggregations](aggregations.md).
- Data comes from FFIEC HMDA Data Browser and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ffiec-cfpb/filers.json`](../../../catalog/models/ffiec-cfpb/filers.json) · Store page: https://www.sandbase.ai/model/ffiec-cfpb/filers
