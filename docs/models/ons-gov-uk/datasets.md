# ONS Datasets API: pricing, parameters and code examples

`ons-gov-uk/datasets` · data API · ONS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ons.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ons-gov-uk%2Fdatasets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To discover which filterable datasets exist before querying observations by dimension codes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ons-gov-uk%2Fdatasets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ons-gov-uk%2Fdatasets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ons-gov-uk/datasets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ons-gov-uk/datasets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ons-gov-uk/datasets", {});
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
	result, err := c.Run(ctx, "ons-gov-uk/datasets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ons-gov-uk/datasets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `offset` | number |  | Offset.  |

## Details

This API returns a paginated list of filterable datasets published by the Office for National Statistics (ONS), covering topics such as economic indicators, demographics, and regional well-being. Each entry includes metadata such as the dataset identifier, publication frequency, and the latest published edition and version numbers. The request takes optional numeric limit and offset parameters to control pagination.

### Use cases

- Identify dataset IDs and their latest edition and version numbers before querying specific observations.
- Catalog available UK statistical datasets along with their publication status and keywords.
- Filter for datasets designated as accredited National Statistics.
- Monitor upcoming release dates and publication frequencies across statistical series.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ons-gov-uk/datasets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "api_url": "https://api.beta.ons.gov.uk/v1/datasets/wellbeing-quarterly",
      "description": "Seasonally and non seasonally-adjusted quarterly estimates of life satisfaction, feeling that the things done in life are worthwhile, happiness and anxiety i...",
      "id": "wellbeing-quarterly",
      "keywords": [
        "well-being"
      ],
      "last_updated": "2023-12-13T09:40:24.204Z",
      "latest_version": {
        "edition": "time-series",
        "href": "https://api.beta.ons.gov.uk/v1/datasets/wellbeing-quarterly/editions/time-series/versions/9",
        "version": 9
      },
      "national_statistic": false,
      "next_release": "TBC",
      "release_frequency": "Quarterly",
      "state": "published",
      "title": "Quarterly personal well-being estimates",
      "unit_of_measure": "Percentage"
    }
  ],
  "limit": 20,
  "next_offset": 20,
  "observed_at_ms": 1798474890123,
  "offset": 0,
  "source_url": "https://api.beta.ons.gov.uk/v1/datasets?limit=20&offset=0",
  "total_count": 339
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of filterable datasets available in the catalog. |
| `items[].id` | Unique string identifier for the dataset, used as the key in downstream dataset endpoints. |
| `items[].title` | Official title of the dataset. |
| `items[].description` | Summary describing the scope, measures, and geographic coverage of the dataset. |
| `items[].release_frequency` | Publication cadence for updates, such as 'Weekly', 'Quarterly', or 'Annual'. |
| `items[].latest_version.edition` | Name of the latest edition branch, such as 'time-series'. |
| `items[].latest_version.version` | Integer indicating the latest published version number for the dataset edition. |
| `items[].national_statistic` | Boolean indicating whether the dataset holds official National Statistic status. |
| `items[].unit_of_measure` | Primary unit of measure used in the dataset, such as 'Percentage', or null if unassigned or variable. |

### Notes

- Pagination is controlled using the `limit` and `offset` query parameters, with the response providing `next_offset` for the subsequent page.
- Use the values from `items[].id`, `items[].latest_version.edition`, and `items[].latest_version.version` to retrieve detailed metadata via [ons-gov-uk/dataset](dataset.md) or fetch filtered values via [ons-gov-uk/observation](observation.md).
- The `unit_of_measure` and `next_release` fields may be null or contain placeholder text such as 'TBC' depending on publication status.
- Data comes from ONS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ons-gov-uk/datasets.json`](../../../catalog/models/ons-gov-uk/datasets.json) · Store page: https://www.sandbase.ai/model/ons-gov-uk/datasets
