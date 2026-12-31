# UPCitemdb Product Page Data API: pricing, parameters and code examples

`upcitemdb/get-upc-page` · data API · UPCitemdb · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/upcitemdb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=upcitemdb%2Fget-upc-page#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading a product's registration details, attributes table, and retailer price listings directly from upcitemdb.com HTML.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=upcitemdb%2Fget-upc-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=upcitemdb%2Fget-upc-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "upcitemdb/get-upc-page", "upc": "012993441012"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('upcitemdb/get-upc-page', {'upc': '012993441012'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("upcitemdb/get-upc-page", {
  "upc": "012993441012"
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
	result, err := c.Run(ctx, "upcitemdb/get-upc-page", sandbase.Params{
		"upc": "012993441012",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/upcitemdb/get-upc-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `upc` | string |  | 8 to 14 digit UPC or EAN barcode.  |
| `url` | string |  | Full upcitemdb.com/upc/<code > URL.  |

## Details

This API retrieves and parses product page data from UPCitemdb using a barcode or a product page URL. It returns product identity details, barcode formats, registration metadata, and retailer price listings. Requests accept an 8 to 14-digit barcode string or a complete product URL.

### Use cases

- Extract retailer price comparisons and store listings for a specific barcode.
- Retrieve standardized UPC-A and EAN-13 representations alongside the country of registration.
- Identify brand names and retail product descriptions from scanned product codes.
- Track price changes and listing update timestamps across various merchant websites.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/upcitemdb/get-upc-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"upc": "012993441012"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `upc` | string | No | 8 to 14 digit UPC or EAN barcode. |
| `url` | string | No | Full upcitemdb.com/upc/<code > URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attributes": [
    {
      "name": "UPC-A",
      "value": "0 12993 44101 2"
    }
  ],
  "brand": "LaCroix",
  "code": "012993441012",
  "country_of_registration": "United States",
  "ean_13": "0 012993 441012",
  "offers": [
    {
      "last_updated": "2020-09-21 20:39:37",
      "price": "$0.89",
      "product_info": "LaCroix Enhanced Sparkling Water Passionfruit - 12 fl oz",
      "store": "Target"
    }
  ],
  "title": "UPC 012993441012 - LaCroix Enhanced Sparkling Water Passionfruit - 12 fl oz",
  "upc_a": "0 12993 44101 2",
  "url": "https://www.upcitemdb.com/upc/012993441012"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | The raw barcode identifier parsed from the request or URL. |
| `title` | The main product title displayed on the item page. |
| `brand` | The brand or manufacturer name associated with the item. |
| `country_of_registration` | The country where the barcode prefix was officially registered. |
| `attributes[].name` | The label for a listed product attribute, such as barcode format or registration country. |
| `attributes[].value` | The value corresponding to the named product attribute. |
| `offers[].store` | The name of the retailer or merchant selling the item. |
| `offers[].price` | The listed selling price formatted as a currency string with a symbol. |
| `offers[].product_info` | The merchant-specific product description or package variant title. |
| `offers[].last_updated` | Timestamp indicating when the merchant offer was last recorded, in YYYY-MM-DD HH:MM:SS format. |

### Notes

- Provide either a `upc` string containing 8 to 14 digits or a full `url` pointing to an item page.
- Offer prices are delivered as display strings with currency signs rather than raw numeric floats.
- To query structured product records directly by barcode without page scraping, refer to [upcitemdb/lookup-upc](lookup-upc.md).
- If you do not have a barcode and need to find items by keyword, use [upcitemdb/search-products](search-products.md).
- Data comes from UPCitemdb and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/upcitemdb/get-upc-page.json`](../../../catalog/models/upcitemdb/get-upc-page.json) · Store page: https://www.sandbase.ai/model/upcitemdb/get-upc-page
