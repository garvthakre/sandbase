# CMS Medicare Provider Data Dataset Records API: pricing, parameters and code examples

`medicare/query-rows` · data API · CMS Medicare Provider Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-medicare-provider-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=medicare%2Fquery-rows#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Pull structured Medicare provider rows by dataset ID. Filter, sort, and paginate records for facility ratings, quality metrics, and locations.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=medicare%2Fquery-rows#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=medicare%2Fquery-rows#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "medicare/query-rows", "dataset_id": "xubh-q36u"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('medicare/query-rows', {'dataset_id': 'xubh-q36u'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("medicare/query-rows", {
  "dataset_id": "xubh-q36u"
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
	result, err := c.Run(ctx, "medicare/query-rows", sandbase.Params{
		"dataset_id": "xubh-q36u",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/medicare/query-rows` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows per page (default 50, max 500).  |
| `offset` | number |  | Zero-based row offset (default 0).  |
| `dataset_id` | string | yes | CMS Provider Data dataset identifier (e.g. xubh-q36u). Pattern: ^[a-z0-9-]+$.  |
| `sort_order` | string |  | Sort direction (asc or desc, default asc).  |
| `continuation` | string |  | Opaque offset cursor from a previous call.  |
| `filter_value` | string |  | Optional value to match against filter_property.  |
| `sort_property` | string |  | Optional column name to sort by.  |
| `filter_operator` | string |  | Optional DKAN comparison operator (default '=').  |
| `filter_property` | string |  | Optional column name to filter on (must be paired with filter_value).  |

## Details

This API queries individual rows of structured data from CMS Medicare Provider Data datasets. It requires a valid `dataset_id` and accepts optional parameters for row filtering, sorting, and pagination.

### Use cases

- Look up hospital overall star ratings and contact details by facility ID.
- Filter Medicare provider datasets by state or county to build regional healthcare directories.
- Compare hospital quality measures such as mortality, safety, and readmission counts across institutions.
- Page through national healthcare facility listings to ingest structured data into a local database.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/medicare/query-rows" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset_id": "xubh-q36u"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque offset cursor from a previous call. |
| `dataset_id` | string | Yes | CMS Provider Data dataset identifier (e.g. xubh-q36u). Pattern: ^[a-z0-9-]+$. |
| `filter_operator` | string | No | Optional DKAN comparison operator (default '='). |
| `filter_property` | string | No | Optional column name to filter on (must be paired with filter_value). |
| `filter_value` | string | No | Optional value to match against filter_property. |
| `limit` | number | No | Rows per page (default 50, max 500). |
| `offset` | number | No | Zero-based row offset (default 0). |
| `sort_order` | string | No | Sort direction (asc or desc, default asc). |
| `sort_property` | string | No | Optional column name to sort by. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "50",
  "dataset_id": "xubh-q36u",
  "limit": 50,
  "offset": 0,
  "row_count": 50,
  "rows": [
    {
      "address": "1108 ROSS CLARK CIRCLE",
      "citytown": "DOTHAN",
      "count_of_facility_mort_measures": "8",
      "count_of_facility_pt_exp_measures": "15",
      "count_of_facility_readm_measures": "11",
      "count_of_facility_safety_measures": "7",
      "count_of_facility_te_measures": "10",
      "count_of_mort_measures_better": "0",
      "count_of_mort_measures_no_different": "8",
      "count_of_mort_measures_worse": "0",
      "count_of_readm_measures_better": "1",
      "count_of_readm_measures_no_different": "9",
      "count_of_readm_measures_worse": "1",
      "count_of_safety_measures_better": "3",
      "count_of_safety_measures_no_different": "4",
      "count_of_safety_measures_worse": "0",
      "countyparish": "HOUSTON",
      "emergency_services": "Yes",
      "facility_id": "010001",
      "facility_name": "SOUTHEAST HEALTH MEDICAL CENTER",
      "hospital_overall_rating": "4",
      "hospital_overall_rating_footnote": "",
      "hospital_ownership": "Government - Hospital District or Authority",
      "hospital_type": "Acute Care Hospitals",
      "meets_criteria_for_birthing_friendly_designation": "Y",
      "mort_group_footnote": "",
      "mort_group_measure_count": "8",
      "pt_exp_group_footnote": "",
      "pt_exp_group_measure_count": "15",
      "readm_group_footnote": "",
      "readm_group_measure_count": "11",
      "safety_group_footnote": "",
      "safety_group_measure_count": "8",
      "state": "AL",
      "te_group_footnote": "",
      "te_group_measure_count": "10",
      "telephone_number": "(334) 793-8701",
      "zip_code": "36301"
    }
  ],
  "source_url": "https://data.cms.gov/provider-data/api/1/datastore/query/xubh-q36u/0?limit=50&offset=0",
  "total_count": 5435
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | An opaque string token representing the next offset cursor to use for paginating subsequent results. |
| `dataset_id` | The unique identifier of the CMS dataset queried, matching the pattern of lowercase alphanumeric characters and hyphens. |
| `row_count` | The total number of record rows returned in the current response page. |
| `total_count` | The total count of matching records across the entire dataset. |
| `rows[].facility_id` | The unique identifier assigned to the healthcare facility by CMS. |
| `rows[].facility_name` | The official operating name of the healthcare facility. |
| `rows[].hospital_overall_rating` | The overall CMS quality star rating for the facility, expressed as an integer string ranging from 1 to 5. |
| `rows[].emergency_services` | Indicates whether the facility provides emergency services, typically formatted as 'Yes' or 'No'. |
| `rows[].meets_criteria_for_birthing_friendly_designation` | A flag indicating if the facility meets CMS birthing-friendly quality standards, reported as 'Y' or 'N'. |
| `source_url` | The direct datastore API query URL generated for the request. |

### Notes

- To discover valid dataset identifiers, query [medicare/search-datasets](search-datasets.md) or inspect specific metadata with [medicare/get-dataset](get-dataset.md).
- Pagination is controlled using `limit` (up to 500 rows, default 50) combined with either `offset` or the opaque `continuation` cursor.
- Filtering requires both `filter_property` and `filter_value` to be set; `filter_operator` defaults to '=' if not specified.
- Data comes from CMS Medicare Provider Data and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/medicare/query-rows.json`](../../../catalog/models/medicare/query-rows.json) · Store page: https://www.sandbase.ai/model/medicare/query-rows
