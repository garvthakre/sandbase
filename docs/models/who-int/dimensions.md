# WHO Global Health Observatory Dimensions API: pricing, parameters and code examples

`who-int/dimensions` · data API · WHO Global Health Observatory · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/who-global-health-observatory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=who-int%2Fdimensions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List the values of one GHO dimension (COUNTRY, REGION, WORLDBANKINCOMEGROUP, SEX, AGEGROUP, ...): code, title and parent (countries carry their WHO region).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=who-int%2Fdimensions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=who-int%2Fdimensions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "who-int/dimensions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('who-int/dimensions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("who-int/dimensions", {});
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
	result, err := c.Run(ctx, "who-int/dimensions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/who-int/dimensions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dimension_code` | string |  | Dimension code from /api/Dimension. Omit or null to list all dimensions. Pattern: ^[A-Za-z0-9_.+-]{1,64}$.  |

## Details

This API returns categories and reference values for World Health Organization Global Health Observatory (GHO) dimensions, such as countries, regions, income groups, and age brackets. Provide an optional dimension code to list its specific breakdown values and parent mappings, or omit the parameter to list all available dimensions.

### Use cases

- Discovering all available dimension categories used to classify WHO health indicators.
- Mapping country codes to their corresponding parent WHO regional offices.
- Retrieving standardized reference lists for demographic breakdowns like sex and age groups.
- Validating dimension codes before querying observation values in the who-int/data API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/who-int/dimensions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dimension_code` | string | No | Dimension code from /api/Dimension. Omit or null to list all dimensions. Pattern: ^[A-Za-z0-9_.+-]{1,64}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complete": true,
  "dimension_code": null,
  "license": {
    "attribution": "Source: World Health Organization, Global Health Observatory (https://www.who.int/data/gho). Licence: CC BY-NC-SA 3.0 IGO.",
    "name": "CC BY-NC-SA 3.0 IGO",
    "restrictions": [
      "non-commercial"
    ],
    "terms_url": "https://www.who.int/about/policies/publishing/data-policy/terms-and-conditions",
    "url": "https://creativecommons.org/licenses/by-nc-sa/3.0/igo/"
  },
  "next_cursor": null,
  "records": [
    {
      "code": "ADVERTISINGTYPE",
      "dimension_code": "DIMENSION",
      "observed_at_ms": 1798474965346,
      "parent_code": null,
      "parent_dimension": null,
      "parent_title": null,
      "source_url": "https://ghoapi.azureedge.net/api/Dimension",
      "title": "SUBSTANCE_ABUSE_ADVERTISING_TYPES"
    }
  ],
  "retrieved_at": "2026-12-28T16:22:46Z",
  "schema_version": "1.0.0",
  "source_updated_at": null,
  "source_url": "https://xmart-api-public.who.int/GHO/REF_DIMENSION?$orderby=DIMENSION_CODE",
  "total_count": 132,
  "upstream_requests": 1,
  "warnings": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dimension_code` | The queried dimension identifier, or null when listing all available dimensions. |
| `total_count` | Total number of records returned in the response. |
| `records[].code` | Unique alphanumeric code identifying the dimension or dimension value. |
| `records[].title` | Human-readable name or label for the dimension or dimension value. |
| `records[].dimension_code` | Classification category for the record, set to 'DIMENSION' when listing dimensions or the parent dimension name when listing values. |
| `records[].parent_code` | Code of the parent grouping, such as a WHO region code for country records, or null if none exists. |
| `records[].parent_title` | Descriptive title of the parent grouping, or null if not applicable. |
| `license.attribution` | Attribution statement and licensing terms required for using the data. |

### Notes

- Omit or pass null for dimension_code to retrieve all reference dimensions; pass a specific code such as COUNTRY or AGEGROUP to retrieve its values.
- The dimension_code parameter accepts strings between 1 and 64 characters matching the pattern ^[A-Za-z0-9_.+-]{1,64}$; invalid or unknown codes return a not_found error.
- Use dimension codes and value codes obtained here to filter metrics retrieved from [who-int/data](data.md).
- Data comes from WHO Global Health Observatory and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/who-int/dimensions.json`](../../../catalog/models/who-int/dimensions.json) · Store page: https://www.sandbase.ai/model/who-int/dimensions
