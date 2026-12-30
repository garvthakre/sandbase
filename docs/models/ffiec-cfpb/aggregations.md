# FFIEC HMDA Data Browser Aggregations API: pricing, parameters and code examples

`ffiec-cfpb/aggregations` · data API · FFIEC HMDA Data Browser · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ffiec-hmda-data-browser.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ffiec-cfpb%2Faggregations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Counts and sums by action taken (or any other data filter) without downloading rows; also the expected row count of a records_list segment.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ffiec-cfpb%2Faggregations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ffiec-cfpb%2Faggregations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ffiec-cfpb/aggregations", "year": "2024"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ffiec-cfpb/aggregations', {'year': '2024'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ffiec-cfpb/aggregations", {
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
	result, err := c.Run(ctx, "ffiec-cfpb/aggregations", sandbase.Params{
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

Same call via the path form: `POST /v1/api/ffiec-cfpb/aggregations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lei` | string |  | Twenty-character Legal Entity Identifier of the filer (`leis` parameter; CSV column lei). Pattern: ^[A-Za-z0-9]{20}$.  |
| `year` | string | yes | HMDA activity year. The Data Browser serves 2018 onward (prod-config dataBrowserYears); one year per call.  |
| `msamd` | string |  | Five-digit MSA/MD code (`msamds` parameter; CSV column derived_msa-md), e.g. 16984. Pattern: ^[0-9]{5}$.  |
| `state` | string |  | Two-letter USPS state or territory code as the API's `states` parameter takes it (WY, CA, PR, GU, VI, AS, MP, DC). Pattern: ^[A-Za-z]{2}$.  |
| `county` | string |  | Five-digit county FIPS code (`counties` parameter; CSV column county_code), e.g. 56021. Pattern: ^[0-9]{5}$.  |
| `filters` | object |  | Data filters passed through to the API as query parameters. The API requires at least one and accepts at most two (400 provide-two-or-less-filter-criteria otherwise); when none is given the program sends…  |

## Details

The FFIEC HMDA Data Browser Aggregations endpoint returns aggregate loan counts and loan-amount sums grouped by specific data filters for a single calendar year. Requests can target a nationwide scope, a single geographic region (state, county, or MSA/MD), or a specific financial institution identified by its Legal Entity Identifier (LEI). It allows users to inspect macro-level lending statistics without retrieving individual loan records.

### Use cases

- Calculate the total dollar volume and count of originated loans versus denied applications for a specific year.
- Determine expected row counts for a filtered dataset before downloading itemized records.
- Compare loan action distributions across specific counties or metropolitan areas.
- Benchmark an individual lender's total annual lending volume against nationwide metrics using their LEI.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ffiec-cfpb/aggregations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"year": "2024"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `county` | string | No | Five-digit county FIPS code (`counties` parameter; CSV column county_code), e.g. 56021. Pattern: ^[0-9]{5}$. |
| `filters` | object | No | Data filters passed through to the API as query parameters. The API requires at least one and accepts at most two (400 provide-two-or-less-filter-criteria otherwise); when none is given the program sends actions_taken=1,2,3,4,5,6,7,8 (every record). Values are the Data Browser's own codes or labels, comma-separated. |
| `lei` | string | No | Twenty-character Legal Entity Identifier of the filer (`leis` parameter; CSV column lei). Pattern: ^[A-Za-z0-9]{20}$. |
| `msamd` | string | No | Five-digit MSA/MD code (`msamds` parameter; CSV column derived_msa-md), e.g. 16984. Pattern: ^[0-9]{5}$. |
| `state` | string | No | Two-letter USPS state or territory code as the API's `states` parameter takes it (WY, CA, PR, GU, VI, AS, MP, DC). Pattern: ^[A-Za-z]{2}$. |
| `year` | string | Yes | HMDA activity year. The Data Browser serves 2018 onward (prod-config dataBrowserYears); one year per call. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "aggregations": [
    {
      "actions_taken": "3",
      "count": 2103462,
      "sum": 444673410000
    }
  ],
  "filters": {
    "actions_taken": "1,2,3,4,5,6,7,8"
  },
  "geography_kind": "nationwide",
  "geography_value": null,
  "lei": null,
  "observed_at_ms": 1798473695908,
  "parameters": {
    "actions_taken": "1,2,3,4,5,6,7,8"
  },
  "query_url": "https://ffiec.cfpb.gov/v2/data-browser-api/view/nationwide/aggregations?years=2024&actions_taken=1,2,3,4,5,6,7,8",
  "retrieved_at": "2026-12-28T16:01:35Z",
  "served_from": "cache",
  "source_url": "https://ffiec.cfpb.gov/data-browser/data/2024?category=nationwide&items=&actions_taken=1,2,3,4,5,6,7,8",
  "total_count": 12259199,
  "total_sum": 3865432525000,
  "year": "2024"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `aggregations[].actions_taken` | The action-taken category code corresponding to this aggregated group (e.g., '3' indicates application denied). |
| `aggregations[].count` | The total number of HMDA records falling into this specific aggregation bucket. |
| `aggregations[].sum` | The sum of all loan amounts within this aggregation bucket, expressed as an integer. |
| `filters` | The filter fields and values applied to bucket the dataset, defaulting to all actions taken (codes 1 through 8) if not specified. |
| `geography_kind` | The geographical level used for the aggregation query, such as 'nationwide', 'state', 'county', or 'msamd'. |
| `total_count` | The aggregate sum of all record counts across all returned aggregation buckets. |
| `total_sum` | The total dollar amount summed across all returned aggregation groups. |
| `year` | The four-digit HMDA activity year represented in the aggregation report (2018 or later). |

### Notes

- Each query accepts exactly one activity year from 2018 onward; multi-year queries are not supported.
- The `filters` object accepts a minimum of one and a maximum of two filtering dimensions; if left empty, it defaults to all action taken codes (`actions_taken=1,2,3,4,5,6,7,8`).
- To extract individual row-level loan applications after confirming aggregate totals, use [ffiec-cfpb/records-list](records-list.md).
- Data comes from FFIEC HMDA Data Browser and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ffiec-cfpb/aggregations.json`](../../../catalog/models/ffiec-cfpb/aggregations.json) · Store page: https://www.sandbase.ai/model/ffiec-cfpb/aggregations
