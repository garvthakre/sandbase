# U.S. CPSC (cpsc.gov) Recall Filter Options API: pricing, parameters and code examples

`cpsc/recall-filter-options` · data API · U.S. CPSC (cpsc.gov) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-s-cpsc-cpsc-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cpsc%2Frecall-filter-options#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a hazard such as Burn or a product category such as Air Fryer to the taxonomy id list_recalls filters on.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cpsc%2Frecall-filter-options#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cpsc%2Frecall-filter-options#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cpsc/recall-filter-options", "kind": "hazard"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cpsc/recall-filter-options', {'kind': 'hazard'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cpsc/recall-filter-options", {
  "kind": "hazard"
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
	result, err := c.Run(ctx, "cpsc/recall-filter-options", sandbase.Params{
		"kind": "hazard",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cpsc/recall-filter-options` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string | yes | Kind.  |
| `query` | string |  | Case-insensitive substring of the label, e.g. 'heater'.  |

## Details

This API returns the taxonomy options, including IDs and descriptive labels, available on the U.S. Consumer Product Safety Commission recall search form. It requires specifying the taxonomy kind and accepts an optional substring query to filter results.

### Use cases

- Look up hazard taxonomy IDs to pass into recall search filters.
- Find product category IDs corresponding to specific items like air fryers or heaters.
- Populate dynamic dropdown menus for recall search interfaces.
- Verify the official CPSC label and ID pairing for compliance reporting.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cpsc/recall-filter-options" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"kind": "hazard"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kind` | string | Yes | Kind. |
| `query` | string | No | Case-insensitive substring of the label, e.g. 'heater'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 65,
  "kind": "hazard",
  "observed_at_ms": 1798441375896,
  "options": [
    {
      "id": "799",
      "label": "Allergic Reaction"
    }
  ],
  "query": null,
  "source_url": "https://www.cpsc.gov/Recalls",
  "total": 65
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of option items returned in the current response. |
| `kind` | The taxonomy type queried, such as hazard. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the data was retrieved from the source. |
| `options[].id` | The unique numeric identifier for the taxonomy option, formatted as a string. |
| `options[].label` | The human-readable name of the hazard or product category. |
| `query` | The search filter substring applied to the labels, or null if no filter was provided. |
| `source_url` | The URL of the CPSC page where the taxonomy values were gathered. |
| `total` | The total number of available options matching the request criteria. |

### Notes

- The returned IDs can be supplied directly to the hazard_id or product_category_id parameters in [cpsc/list-recalls](list-recalls.md).
- Filtering by the query parameter performs a case-insensitive substring match on the label values.
- The response includes an observed_at_ms timestamp recording when the select options were captured from the source page.
- Data comes from U.S. CPSC (cpsc.gov) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cpsc/recall-filter-options.json`](../../../catalog/models/cpsc/recall-filter-options.json) · Store page: https://www.sandbase.ai/model/cpsc/recall-filter-options
