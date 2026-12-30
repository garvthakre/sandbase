# ONS Dimension Options API: pricing, parameters and code examples

`ons-gov-uk/dimension-options` · data API · ONS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ons.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ons-gov-uk%2Fdimension-options#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To look up valid codes for a dimension before calling `observations`; an unknown code there yields zero observations, not an error.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ons-gov-uk%2Fdimension-options#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ons-gov-uk%2Fdimension-options#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ons-gov-uk/dimension-options", "dataset_id": "cpih01", "dimension": "aggregate"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ons-gov-uk/dimension-options', {'dataset_id': 'cpih01', 'dimension': 'aggregate'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ons-gov-uk/dimension-options", {
  "dataset_id": "cpih01",
  "dimension": "aggregate"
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
	result, err := c.Run(ctx, "ons-gov-uk/dimension-options", sandbase.Params{
		"dataset_id": "cpih01",
		"dimension": "aggregate",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ons-gov-uk/dimension-options` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `offset` | number |  | Offset.  |
| `edition` | string |  | Defaults to the latest version's edition. Pattern: ^[A-Za-z0-9_-]{1,80}$.  |
| `version` | number |  | Defaults to the latest version.  |
| `dimension` | string | yes | Dimension name from `dataset` (time, geography, aggregate ...). Pattern: ^[A-Za-z0-9_-]{1,80}$.  |
| `dataset_id` | string | yes | Pattern: ^[A-Za-z0-9_-]{2,80}$.  |

## Details

This API returns the valid option codes and descriptive labels for a specific dimension within an Office for National Statistics (ONS) dataset version. It requires a dataset identifier and dimension name, such as aggregate, geography, or time. It also supports optional filters for edition, version number, limit, and offset.

### Use cases

- Look up valid dimension codes before querying data points with [ons-gov-uk/observation](observation.md).
- Populate user interface dropdowns and filter controls with human-readable dimension labels.
- Map standardized statistical codes, such as geography or industry categories, to their full descriptive titles.
- Paginate through available reporting time periods for a given dataset release.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ons-gov-uk/dimension-options" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset_id": "cpih01", "dimension": "aggregate"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset_id` | string | Yes | Pattern: ^[A-Za-z0-9_-]{2,80}$. |
| `dimension` | string | Yes | Dimension name from `dataset` (time, geography, aggregate ...). Pattern: ^[A-Za-z0-9_-]{1,80}$. |
| `edition` | string | No | Defaults to the latest version's edition. Pattern: ^[A-Za-z0-9_-]{1,80}$. |
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |
| `version` | number | No | Defaults to the latest version. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "dataset_id": "cpih01",
  "dimension": "aggregate",
  "edition": "time-series",
  "limit": 100,
  "next_offset": 100,
  "observed_at_ms": 1798474890378,
  "offset": 0,
  "options": [
    {
      "label": "Overall Index",
      "option": "CP00"
    }
  ],
  "source_url": "https://api.beta.ons.gov.uk/v1/datasets/cpih01/editions/time-series/versions/67/dimensions/aggregate/options?limit=100&offset=0",
  "total_count": 122,
  "version": 67
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dataset_id` | The unique identifier of the queried dataset. |
| `dimension` | The name of the dimension whose options are listed. |
| `edition` | The edition identifier of the dataset version. |
| `version` | The numeric version of the dataset queried. |
| `options[].option` | The alphanumeric code used to filter observations for this dimension. |
| `options[].label` | The human-readable description corresponding to the dimension option code. |
| `total_count` | The total number of available options for this dimension across all pages. |
| `count` | The number of options returned in the current response. |
| `offset` | The zero-based starting index of the current page of results. |
| `next_offset` | The offset value to pass in the next request to fetch the subsequent page of options. |

### Notes

- If not specified, `edition` and `version` default to the dataset's latest available release.
- Valid dimension names can be discovered by inspecting the dataset metadata via [ons-gov-uk/dataset](dataset.md).
- Filtering by an invalid dimension code in [ons-gov-uk/observation](observation.md) yields zero observations rather than an explicit error.
- Results are paginated using `limit` and `offset`, with `total_count` indicating the full size of the option list.
- Data comes from ONS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ons-gov-uk/dimension-options.json`](../../../catalog/models/ons-gov-uk/dimension-options.json) · Store page: https://www.sandbase.ai/model/ons-gov-uk/dimension-options
