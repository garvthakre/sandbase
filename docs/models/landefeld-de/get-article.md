# Landefeld industrial parts catalogue Get Article API: pricing, parameters and code examples

`landefeld-de/get-article` · data API · Landefeld industrial parts catalogue · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/landefeld-industrial-parts-catalogue.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=landefeld-de%2Fget-article#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Full details for an article number returned by search_articles or list_group_articles, or for a pasted landefeld.de article URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=landefeld-de%2Fget-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=landefeld-de%2Fget-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "landefeld-de/get-article", "article_number": "KH 14 B E"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('landefeld-de/get-article', {'article_number': 'KH 14 B E'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("landefeld-de/get-article", {
  "article_number": "KH 14 B E"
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
	result, err := c.Run(ctx, "landefeld-de/get-article", sandbase.Params{
		"article_number": "KH 14 B E",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/landefeld-de/get-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a landefeld.de/.com article page URL.  |
| `article_number` | string |  | Landefeld article number as the shop writes it, e.g. `KH 14 B E`.  |

## Details

This API retrieves full product details for an industrial component listed in the Landefeld catalogue using an article number or page URL. Returned data includes current net pricing, stock availability, GTIN, technical specifications, customs codes, documentation, and product imagery. It also provides related accessory groups and direct product page links across multiple languages.

### Use cases

- Retrieve pricing, lead time, and stock availability for a known part number before submitting a purchase order.
- Fetch technical specifications, material descriptions, and dimensions to populate an internal parts catalog.
- Download PDF data sheets, catalogue pages, and CAD model references for engineering validation.
- Look up customs tariff codes and unit shipping weights to calculate international import duties and logistics costs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/landefeld-de/get-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"article_number": "KH 14 B E"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `article_number` | string | No | Landefeld article number as the shop writes it, e.g. `KH 14 B E`. |
| `url` | string | No | Alternatively a landefeld.de/.com article page URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "accessories": [
    {
      "article_count": 35,
      "group_id": "DNT1818MS",
      "image_url": "https://www.landefeld.de/shop/media/thumbnails/produkte/dntms.jpg",
      "title": "Doppelnippel trennbar mit Außengewinde - konisch dichtend, bis 25 bar",
      "url": "https://www.landefeld.de/gruppe/de/doppelnippel-trennbar-mit-aussengewinde-konisch-dichtend-bis-25-bar/DNT1818MS"
    }
  ],
  "article_id": 146311,
  "article_number": "KH 14 B E",
  "availability": "Ja",
  "country": "DE",
  "currency": "EUR",
  "customs_code": "84818081",
  "days_until_available": 0,
  "description": [
    {
      "heading": "Werkstoffe",
      "text": "Körper: Messing vernickelt, Kugel: Messing verchromt, Dichtungen: PTFE / NBR, Griff: Stahl verzinkt (Knebelgriff: Aluminium)"
    }
  ],
  "documents": [
    {
      "description": "Katalogseite Atlas 9 (Seite 506y)",
      "document_id": 4051749,
      "file": "atlas9_seiten/506y.pdf",
      "protected": false,
      "type": "Dokument",
      "url": "https://www.landefeld.de/shop/media/atlas9_seiten/506y.pdf"
    }
  ],
  "found_as": [],
  "group_id": "KH14BE",
  "group_url": "https://www.landefeld.de/gruppe/de/kugelhaehne-2-teilig-voller-durchgang-kurze-bauform-pn-25-eco-line-/KH14BE",
  "gtin": "4050571409838",
  "hazardous": false,
  "image_url": "https://www.landefeld.de/shop/media/thumbnails/produkte/kh14be_146311_4501.jpg",
  "images": [
    {
      "description": "360-Grad Ansicht:  KH 14 B E - Messing-Kugelhahn, Eco-Line, Rp 1/4\", 0 - 25bar",
      "document_id": 113431,
      "file": "360grad/14/146311",
      "protected": false,
      "type": "Rundumansicht",
      "url": null
    }
  ],
  "language": "de",
  "languages": {
    "cs": "https://www.landefeld.com/artikel/cs/mosazny-kulovy-kohout-eco-line-rp-14-0-az-25bar/KH%2014%20B%20E",
    "da": "https://www.landefeld.com/artikel/da/messing-kugleventil-eco-line-rp-14-0-til-25bar/KH%2014%20B%20E",
    "de": "https://www.landefeld.de/artikel/de/messing-kugelhahn-eco-line-rp-14-0-25bar/KH%2014%20B%20E",
    "en": "https://www.landefeld.com/artikel/en/brass-ball-valve-eco-line-rp-14-0-to-25bar/KH%2014%20B%20E",
    "es": "https://www.landefeld.com/artikel/es/valvula-de-bola-de-laton-eco-line-rp-14-0-hasta-25bar/KH%2014%20B%20E",
    "fr": "https://www.landefeld.com/artikel/fr/vanne-a-boisseau-spherique-en-laiton-eco-line-rp-14-0-a-25bar/KH%2014%20B%20E",
    "it": "https://www.landefeld.com/artikel/it/rubinetto-a-sfera-in-ottone-eco-line-rp-14-0-fino-a-25bar/KH%2014%20B%20E",
    "nl": "https://www.landefeld.com/artikel/nl/messing-kogelventiel-eco-line-rp-14-0-tot-25bar/KH%2014%20B%20E",
    "pl": "https://www.landefeld.com/artikel/pl/zawor-kulowy-mosiezny-eco-line-rp-14-0-do-25-bar/KH%2014%20B%20E",
    "sl": "https://www.landefeld.com/artikel/sl/brass-ball-valve-eco-line-rp-14-0-do-25bar/KH%2014%20B%20E"
  },
  "name": "Messing-Kugelhahn, Eco-Line, Rp 1/4\", 0 - 25bar",
  "observed_at_ms": 1798477459181,
  "original_part": false,
  "pack_size": 1,
  "path": [
    {
      "id": "{D5196351-71C0-4CAF-A696-EA3642916CB4}",
      "title": "Kugelhähne - Klappen - Rückschlagventile - Schmutzfänger",
      "type": "category",
      "url": "https://www.landefeld.de/katalog/de/kugelhaehne-klappen-rueckschlagventile-schmutzfaenger/%7BD5196351-71C0-4CAF-A696-EA3642916CB4%7D"
    }
  ],
  "price": {
    "currency": "EUR",
    "discount_percent": 0,
    "net": 8.47,
    "tiered": false
  },
  "rohs_compliant": true,
  "schema_org": {
    "availability": "http://schema.org/InStock",
    "brand": "Landefeld",
    "currency": "EUR",
    "price": "8.47"
  },
  "specs": [
    {
      "name": "Ausführung",
      "url": null,
      "value": "Standard"
    }
  ],
  "title": "Messing-Kugelhahn, Eco-Line, Rp 1/4\", 0 - 25bar",
  "unit": "STK",
  "url": "https://www.landefeld.de/artikel/de/messing-kugelhahn-eco-line-rp-14-0-25bar/KH%2014%20B%20E",
  "weight": "120 g / Stk."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `article_number` | The official Landefeld part number as formatted in the catalogue, such as 'KH 14 B E'. |
| `price.net` | The net price per unit as a numeric float, denominated in the currency specified in price.currency (EUR). |
| `availability` | Stock status indicator as text, such as 'Ja' for items currently in stock. |
| `customs_code` | The standard international customs tariff classification code (HS code) for trade compliance. |
| `weight` | The weight per unit formatted as a descriptive string including the unit of measure, such as '120 g / Stk.'. |
| `specs[]` | List of technical attributes containing the specification name and its corresponding value. |
| `documents[].url` | Direct download link for technical documentation such as PDF catalogue pages, or null if the document is access-protected. |
| `accessories[].group_id` | Product group identifier for associated accessory items that can be looked up in the catalogue. |
| `languages` | Map of two-letter language codes to their localized Landefeld product URLs. |

### Notes

- Requests accept either an `article_number` string (e.g., matching IDs from [landefeld-de/search-articles](search-articles.md) or [landefeld-de/list-group-articles](list-group-articles.md)) or a direct Landefeld article page URL.
- Certain proprietary resources, such as 3D CAD files in the `documents` array, have `protected: true` and return a `null` download URL.
- Spacing in the `article_number` must match the vendor's catalog formatting exactly (e.g., 'KH 14 B E' rather than 'KH14BE').
- Data comes from Landefeld industrial parts catalogue and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/landefeld-de/get-article.json`](../../../catalog/models/landefeld-de/get-article.json) · Store page: https://www.sandbase.ai/model/landefeld-de/get-article
