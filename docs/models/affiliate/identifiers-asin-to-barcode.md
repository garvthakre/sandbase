# Affiliate.com Identifiers ASIN to Barcode API: pricing, parameters and code examples

`affiliate/identifiers-asin-to-barcode` · data API · Affiliate.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/affiliate-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=affiliate%2Fidentifiers-asin-to-barcode#inspect)

**Price:** variable (reference: $0.05) · **Modes:** sync

Find the UPC/EAN barcodes behind Amazon ASINs, to match an Amazon listing to other retailers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.05)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=affiliate%2Fidentifiers-asin-to-barcode#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=affiliate%2Fidentifiers-asin-to-barcode#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "affiliate/identifiers-asin-to-barcode", "asins": ["B0C792QRW6", "B00AQUO5RI"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('affiliate/identifiers-asin-to-barcode', {'asins': ['B0C792QRW6', 'B00AQUO5RI']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("affiliate/identifiers-asin-to-barcode", {
  "asins": [
    "B0C792QRW6",
    "B00AQUO5RI"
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
	result, err := c.Run(ctx, "affiliate/identifiers-asin-to-barcode", sandbase.Params{
		"asins": []any{"B0C792QRW6", "B00AQUO5RI"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/affiliate/identifiers-asin-to-barcode` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `asins` | array | yes | Amazon ASINs, 1 to 10 per call (upstream limit).  |
| `locale` | string |  | Amazon marketplace, for example `US`, `GB`, `DE`. Defaults to `US`.  |

## Details

This API converts Amazon Standard Identification Numbers (ASINs) into standard retail barcodes such as UPCs and EANs. It accepts a list of up to 10 ASINs alongside an optional Amazon marketplace locale code. The response returns an object mapping each input ASIN to an array of matching barcode strings.

### Use cases

- Cross-referencing Amazon catalog listings with inventory in internal warehouse management systems.
- Matching Amazon products to listings from other retail stores for cross-merchant price tracking.
- Converting scraped Amazon ASINs into standard UPCs or EANs for unified product catalog ingestion.
- Identifying universal product barcodes to map affiliate links across multiple network merchants.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/affiliate/identifiers-asin-to-barcode" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asins": ["B0C792QRW6", "B00AQUO5RI"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asins` | array<string> | Yes | Amazon ASINs, 1 to 10 per call (upstream limit). |
| `locale` | string | No | Amazon marketplace, for example `US`, `GB`, `DE`. Defaults to `US`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "B00AQUO5RI": [
      "0615822003643"
    ],
    "B0C792QRW6": [
      "0887276760049"
    ]
  },
  "meta": {
    "config": {
      "asin": {
        "locale": "US"
      }
    },
    "from": "asin",
    "from_total": 2,
    "locale": "us",
    "to": "barcode",
    "to_total": 2
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data` | An object mapping each requested ASIN to an array of corresponding barcode strings. |
| `meta.config.asin.locale` | The Amazon marketplace region configured for the lookup, such as US. |
| `meta.from` | The source identifier format, which is fixed as asin. |
| `meta.from_total` | The total number of input ASINs processed in the request. |
| `meta.locale` | The lowercase code of the Amazon marketplace locale queried. |
| `meta.to` | The target identifier format returned, which is fixed as barcode. |
| `meta.to_total` | The total number of input ASINs successfully resolved to at least one barcode. |

### Notes

- Requests accept a minimum of 1 and a maximum of 10 ASIN strings in the asins parameter.
- If an ASIN does not have any corresponding barcodes, its value in the data object is an empty array [].
- The locale parameter defaults to US if omitted, but accepts other regions such as GB or DE.
- To perform the inverse lookup, use the [affiliate/identifiers-barcode-to-asin](identifiers-barcode-to-asin.md) API.
- Data comes from Affiliate.com and is returned as the source publishes it.

### Pricing

$0.05 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/affiliate/identifiers-asin-to-barcode.json`](../../../catalog/models/affiliate/identifiers-asin-to-barcode.json) · Store page: https://www.sandbase.ai/model/affiliate/identifiers-asin-to-barcode
