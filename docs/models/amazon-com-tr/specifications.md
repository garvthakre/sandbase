# Amazon Turkey Specifications API: pricing, parameters and code examples

`amazon-com-tr/specifications` · data API · Amazon Turkey · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-turkey.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-com-tr%2Fspecifications#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Full specifications after product; same page, more fields.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-tr%2Fspecifications#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-tr%2Fspecifications#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-com-tr/specifications", "asin": "B0CS6DXTJ2"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-com-tr/specifications', {'asin': 'B0CS6DXTJ2'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-com-tr/specifications", {
  "asin": "B0CS6DXTJ2"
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
	result, err := c.Run(ctx, "amazon-com-tr/specifications", sandbase.Params{
		"asin": "B0CS6DXTJ2",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-com-tr/specifications` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An amazon.com.tr product URL (/dp/{asin}, /gp/product/{asin}, /gp/aw/d/{asin}); alternative to asin.  |
| `asin` | string |  | 10-character ASIN, e.g. B0CS6DXTJ2. Pattern: ^[A-Za-z0-9]{10}$.  |

## Details

This API extracts technical specifications, overview attributes, bullet points, and description text for a product listed on Amazon Turkey (amazon.com.tr). It requires either a 10-character Amazon Standard Identification Number (ASIN) or a valid Amazon Turkey product URL.

### Use cases

- Populating detailed product specification tables in an e-commerce catalog.
- Comparing technical parameters and hardware compatibility across electronics listings.
- Extracting localized Turkish feature bullets and marketing copy for translation or analysis.
- Verifying manufacturer-provided dimensions, ports, and hardware specs against competitor products.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-com-tr/specifications" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B0CS6DXTJ2"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | 10-character ASIN, e.g. B0CS6DXTJ2. Pattern: ^[A-Za-z0-9]{10}$. |
| `url` | string | No | An amazon.com.tr product URL (/dp/{asin}, /gp/product/{asin}, /gp/aw/d/{asin}); alternative to asin. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B0CS6DXTJ2",
  "country": "TR",
  "description": null,
  "details": [
    {
      "name": "Ürünün Özel Kullanım Alanları",
      "value": "Telefonlar, Tabletler, Bilgisayarlar"
    }
  ],
  "features": [
    "FIIO KA11, akıllı telefonlar, tabletler ve bilgisayarlarla bağlantı kurulabilen özel bir HiFi USB adaptörüdür. İç kısımda daha yüksek kaliteli bir dinleme de..."
  ],
  "observed_at_ms": 1798477269242,
  "overview": [
    {
      "name": "Uyumlu Cihazlar",
      "value": "PC, Dizüstü Bilgisayarlar, Cep Telefonları, Tabletler, Oyun Konsolları, MP3 Çalarlar"
    }
  ],
  "title": "FIIO KA11 Ultra Kompakt Kulaklık Amplifikatörlü Taşınabilir DAC/Tip C)",
  "url": "https://www.amazon.com.tr/dp/B0CS6DXTJ2"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asin` | The 10-character Amazon Standard Identification Number for the queried product. |
| `country` | The two-letter ISO country code for the marketplace, which is 'TR'. |
| `description` | The main body text of the product description, or null if not available on the page. |
| `details[]` | Key-value pairs parsed from the product information and technical details section. |
| `details[].name` | The label or attribute name of the technical detail. |
| `details[].value` | The corresponding value for the technical detail attribute. |
| `features[]` | An array of text strings containing the product's top feature bullet points. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the data was retrieved. |
| `overview[]` | Key-value pairs parsed from the quick product overview section (po-* elements). |
| `url` | The canonical amazon.com.tr product URL that was accessed. |

### Notes

- Requests require either a 10-character string in `asin` or a full Amazon Turkey URL in `url`.
- For general pricing, availability, and high-level product metadata, use [amazon-com-tr/product](product.md).
- Fields such as `description` return `null` if the listing does not contain an extended description block.
- Data comes from Amazon Turkey and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-com-tr/specifications.json`](../../../catalog/models/amazon-com-tr/specifications.json) · Store page: https://www.sandbase.ai/model/amazon-com-tr/specifications
