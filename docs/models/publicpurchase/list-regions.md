# Publicpurchase.com List Regions API: pricing, parameters and code examples

`publicpurchase/list-regions` · data API · Publicpurchase.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/publicpurchase-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=publicpurchase%2Flist-regions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here when you need the exact region codes; otherwise pass a known state or province code straight to `list_agencies`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=publicpurchase%2Flist-regions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=publicpurchase%2Flist-regions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "publicpurchase/list-regions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('publicpurchase/list-regions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("publicpurchase/list-regions", {});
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
	result, err := c.Run(ctx, "publicpurchase/list-regions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/publicpurchase/list-regions` with the body above minus `model`.

## Details

This API returns the complete list of supported geographic regions—including US states, US territories, and Canadian provinces—along with their corresponding two-letter codes. It takes no request parameters and outputs all available regions in a single call. Use this endpoint to look up valid region codes before querying agencies by location.

### Use cases

- Populate a regional dropdown filter in procurement search interfaces.
- Look up two-letter region codes required by agency search endpoints.
- Map full state and province names to their standardized two-character abbreviations.
- Verify the full set of jurisdictions supported for bid tracking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/publicpurchase/list-regions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 68,
  "observed_at_ms": 1798473354190,
  "regions": [
    {
      "code": "AL",
      "country": "US",
      "name": "Alabama"
    }
  ],
  "source_url": "https://www.publicpurchase.com/gems/global/home/home"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of regions returned in the response. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the region directory was retrieved. |
| `regions[]` | An array containing individual region records. |
| `regions[].code` | The two-letter postal abbreviation representing the state, province, or territory. |
| `regions[].country` | The two-letter country code for the jurisdiction, such as US. |
| `regions[].name` | The full name of the state, territory, or province. |
| `source_url` | The URL of the Public Purchase page from which the region list was retrieved. |

### Notes

- This endpoint accepts an empty request body and requires no query parameters.
- The returned list is unpaginated and delivers all supported regions in a single response.
- Use the `regions[].code` value as the region filter parameter when calling [publicpurchase/list-agencies](list-agencies.md).
- Data comes from Publicpurchase.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/publicpurchase/list-regions.json`](../../../catalog/models/publicpurchase/list-regions.json) · Store page: https://www.sandbase.ai/model/publicpurchase/list-regions
