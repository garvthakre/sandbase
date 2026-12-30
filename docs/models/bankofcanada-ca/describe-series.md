# Bank of Canada Describe Series API: pricing, parameters and code examples

`bankofcanada-ca/describe-series` · data API · Bank of Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bank-of-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bankofcanada-ca%2Fdescribe-series#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Checking what a Valet series measures and its unit, or listing the series inside a group, before fetching observations.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bankofcanada-ca%2Fdescribe-series#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bankofcanada-ca%2Fdescribe-series#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bankofcanada-ca/describe-series", "series": "FXUSDCAD"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bankofcanada-ca/describe-series', {'series': 'FXUSDCAD'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bankofcanada-ca/describe-series", {
  "series": "FXUSDCAD"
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
	result, err := c.Run(ctx, "bankofcanada-ca/describe-series", sandbase.Params{
		"series": "FXUSDCAD",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bankofcanada-ca/describe-series` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `group` | string |  | Group name, e.g. bond_yields_benchmark. Exclusive with series. Pattern: ^[A-Za-z0-9._-]+$.  |
| `series` | string |  | Series name, e.g. FXUSDCAD. Exclusive with group. Pattern: ^[A-Za-z0-9._-]+$.  |

## Details

This API returns metadata for a single Bank of Canada series or series group, including its label, description, observation frequency, measurement unit, and member series. Requests require either a `series` identifier or a `group` identifier as input. The two parameters are mutually exclusive.

### Use cases

- Check the unit of measurement and reporting frequency of a series before querying its data points.
- Retrieve the member series names contained within a specific series group.
- Display descriptive labels and definitions alongside exchange rate or interest rate charts.
- Obtain the direct observation endpoint URL for a known Bank of Canada series code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bankofcanada-ca/describe-series" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"series": "FXUSDCAD"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `group` | string | No | Group name, e.g. bond_yields_benchmark. Exclusive with series. Pattern: ^[A-Za-z0-9._-]+$. |
| `series` | string | No | Series name, e.g. FXUSDCAD. Exclusive with group. Pattern: ^[A-Za-z0-9._-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: Bank of Canada",
  "date_format": "daily",
  "description": "Daily average exchange rate of the US dollar in Canadian dollars.",
  "frequency": "Business daily",
  "group_series": [],
  "kind": "series",
  "label": "USD/CAD",
  "name": "FXUSDCAD",
  "observations_url": "https://www.bankofcanada.ca/valet/observations/FXUSDCAD/json",
  "observed_at_ms": 1798477836609,
  "page_url": null,
  "source_url": "https://www.bankofcanada.ca/valet/series/FXUSDCAD/json",
  "terms_url": "https://www.bankofcanada.ca/terms/",
  "unit": "Canadian dollars per US dollar"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The unique identifier string for the requested series or group. |
| `label` | The human-readable title or pair designation, such as USD/CAD. |
| `description` | A summary detailing what the indicator measures. |
| `unit` | The unit of measurement for data values, such as Canadian dollars per US dollar. |
| `frequency` | The reporting frequency of the observations, such as Business daily. |
| `date_format` | The cadence or date granularity of the series data, such as daily. |
| `kind` | The classification of the metadata record, indicating either series or group. |
| `group_series` | An array of series identifiers belonging to the group, which is empty when inspecting an individual series. |
| `observations_url` | The direct source URL to fetch observation records for the series. |

### Notes

- You must specify either `series` or `group`; providing both or neither will result in an error.
- Both `series` and `group` identifiers must conform to the regex pattern ^[A-Za-z0-9._-]+$.
- To find series codes, use [bankofcanada-ca/search-series](search-series.md), and use [bankofcanada-ca/observations](observations.md) to retrieve the numerical values.
- Data comes from Bank of Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bankofcanada-ca/describe-series.json`](../../../catalog/models/bankofcanada-ca/describe-series.json) · Store page: https://www.sandbase.ai/model/bankofcanada-ca/describe-series
