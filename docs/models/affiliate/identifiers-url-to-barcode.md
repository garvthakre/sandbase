# Affiliate.com Identifiers URL to Barcode API: pricing, parameters and code examples

`affiliate/identifiers-url-to-barcode` · data API · Affiliate.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/affiliate-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=affiliate%2Fidentifiers-url-to-barcode#inspect)

**Price:** variable (reference: $0.05) · **Modes:** sync

Turn a retailer product page URL into its UPC/EAN barcodes, to look the same product up elsewhere.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.05)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=affiliate%2Fidentifiers-url-to-barcode#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=affiliate%2Fidentifiers-url-to-barcode#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "affiliate/identifiers-url-to-barcode", "urls": ["https://www.amazon.com/dp/B0C792QRW6"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('affiliate/identifiers-url-to-barcode', {'urls': ['https://www.amazon.com/dp/B0C792QRW6']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("affiliate/identifiers-url-to-barcode", {
  "urls": [
    "https://www.amazon.com/dp/B0C792QRW6"
  ]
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
	result, err := c.Run(ctx, "affiliate/identifiers-url-to-barcode", sandbase.Params{
		"urls": []any{"https://www.amazon.com/dp/B0C792QRW6"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/affiliate/identifiers-url-to-barcode` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `urls` | array | yes | Full product page URLs from retailers such as Amazon, Walmart, Target, Home Depot or Best Buy; 1 to 10 per call.  |

## Details

This API resolves product page URLs from major retailers into standard product barcodes such as UPCs and EANs. It accepts an array of 1 to 10 retailer URLs per request and returns a dictionary mapping each normalized URL to a list of matching barcode strings.

### Use cases

- Identify universal product barcodes from retailer links to locate identical items across other stores.
- Normalize disparate retailer catalog links into standard UPC or EAN identifiers for internal inventory mapping.
- Verify product barcodes from web links before checking prices with barcode-based product search APIs.
- Automate cross-retailer product matching in price monitoring workflows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/affiliate/identifiers-url-to-barcode" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"urls": ["https://www.amazon.com/dp/B0C792QRW6"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `urls` | array<string> | Yes | Full product page URLs from retailers such as Amazon, Walmart, Target, Home Depot or Best Buy; 1 to 10 per call. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "https://www.amazon.com/dp/B0C792QRW6": [
      "0887276760049"
    ]
  },
  "meta": {
    "from": "url",
    "from_total": 1,
    "to": "barcode",
    "to_total": 1
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data` | An object mapping each submitted and normalized product URL to an array of identified barcode strings. |
| `meta` | An object containing summary details and counts for the translation request. |
| `meta.from` | The type of input identifier supplied in the request, set to "url". |
| `meta.from_total` | The total number of input URLs processed in the request. |
| `meta.to` | The type of output identifier produced by the lookup, set to "barcode". |
| `meta.to_total` | The total number of input URLs that resolved to at least one barcode. |

### Notes

- Requests accept an array containing between 1 and 10 full product URLs from supported retailers like Amazon, Walmart, Target, Home Depot, and Best Buy.
- URLs that do not match any known product return an empty array (`[]`).
- To resolve Amazon identifiers directly without a URL, use [affiliate/identifiers-asin-to-barcode](identifiers-asin-to-barcode.md).
- Data comes from Affiliate.com and is returned as the source publishes it.

### Pricing

$0.05 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/affiliate/identifiers-url-to-barcode.json`](../../../catalog/models/affiliate/identifiers-url-to-barcode.json) · Store page: https://www.sandbase.ai/model/affiliate/identifiers-url-to-barcode
