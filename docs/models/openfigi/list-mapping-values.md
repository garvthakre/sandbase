# Bloomberg OpenFIGI Mapping Filter Values API: pricing, parameters and code examples

`openfigi/list-mapping-values` · data API · Bloomberg OpenFIGI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bloomberg-openfigi.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openfigi%2Flist-mapping-values#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

When you need valid values for OpenFIGI mapping or search filters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openfigi%2Flist-mapping-values#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openfigi%2Flist-mapping-values#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openfigi/list-mapping-values", "key": "idType"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openfigi/list-mapping-values', {'key': 'idType'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openfigi/list-mapping-values", {
  "key": "idType"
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
	result, err := c.Run(ctx, "openfigi/list-mapping-values", sandbase.Params{
		"key": "idType",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openfigi/list-mapping-values` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `key` | string | yes | OpenFIGI reference field name.  |

## Details

This API returns the official OpenFIGI enumeration values for a specified reference field, such as identifier types, exchange codes, or currencies. It requires a JSON request body containing the single property key set to the target field name. The response provides the total count of allowed values along with an array of permitted string constants.

### Use cases

- Populate dropdown menus in trading and portfolio applications with valid OpenFIGI identifier types.
- Validate exchange codes and market identifier codes (MICs) before submitting batch identifier mapping jobs.
- Discover valid currency codes and security types to construct precise instrument search queries.
- Sync internal reference data tables with official OpenFIGI enumeration definitions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openfigi/list-mapping-values" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"key": "idType"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `key` | string | Yes | OpenFIGI reference field name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "key": "idType",
  "total": 28,
  "values": [
    "BARCLAYS_TICKER"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `key` | The reference field name that was queried, such as idType. |
| `total` | The total number of valid enumeration values available for the specified field. |
| `values` | An array containing all valid string values for the requested reference field. |
| `values[]` | An individual permitted enumeration string value for the field. |

### Notes

- The request body requires a key string matching a valid OpenFIGI reference field name, such as idType, marketSecDes, exchCode, micCode, currency, securityType, or securityType2.
- The endpoint returns all available values in a single payload without pagination parameters.
- Enumeration values obtained from this endpoint can be used directly in mapping requests with [openfigi/map-identifier](map-identifier.md) and search filters with [openfigi/search-instruments](search-instruments.md).
- Data comes from Bloomberg OpenFIGI and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openfigi/list-mapping-values.json`](../../../catalog/models/openfigi/list-mapping-values.json) · Store page: https://www.sandbase.ai/model/openfigi/list-mapping-values
