# QuintoAndar Brazil Real Estate Property Listings API: pricing, parameters and code examples

`quintoandar-com-br/search-listings` · data API · QuintoAndar Brazil Real Estate · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/quintoandar-brazil-real-estate.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=quintoandar-com-br%2Fsearch-listings#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding apartments, houses, condos, or studios for rent or sale in Brazilian cities and neighborhoods.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=quintoandar-com-br%2Fsearch-listings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=quintoandar-com-br%2Fsearch-listings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "quintoandar-com-br/search-listings", "location": "sao-paulo-sp-brasil"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('quintoandar-com-br/search-listings', {'location': 'sao-paulo-sp-brasil'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("quintoandar-com-br/search-listings", {
  "location": "sao-paulo-sp-brasil"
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
	result, err := c.Run(ctx, "quintoandar-com-br/search-listings", sandbase.Params{
		"location": "sao-paulo-sp-brasil",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/quintoandar-com-br/search-listings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full QuintoAndar /alugar/imovel/ or /comprar/imovel/ search URL.  |
| `mode` | string |  | Transaction mode: rent or sale (default rent).  |
| `limit` | number |  | Maximum listings to return from the page (default 24).  |
| `bedrooms` | number |  | Optional minimum bedroom count (1 to 4); the site returns listings with this many bedrooms or more.  |
| `location` | string |  | QuintoAndar city, neighborhood, or street slug (e.g. sao-paulo-sp-brasil, pinheiros-sao-paulo-sp-brasil, rua-senador-cesar-lacerda-vergueiro-sumarezinho-sao-paulo-sp-brasil). Pattern: ^[a-z0-9]+(?:-[a-z0-9]+)*$.  |
| `max_price` | number |  | Optional maximum price in BRL: the sale price in sale mode, the total monthly cost (rent plus fees) in rent mode.  |
| `min_price` | number |  | Optional minimum price in BRL: the sale price in sale mode, the total monthly cost (rent plus fees) in rent mode.  |
| `property_type` | string |  | Optional property type filter.  |

## Details

This API searches QuintoAndar real estate listings for rent or sale across Brazilian cities, neighborhoods, and streets. It returns structured property details including monthly costs, sale prices, property specifications, amenities, and geographic coordinates. Searches accept either location slugs with optional filters for price, bedrooms, and property type, or direct QuintoAndar search URLs.

### Use cases

- Monitoring available rental apartments and houses in specific neighborhoods of São Paulo or Rio de Janeiro.
- Tracking real estate sale prices and estimated rental yields across Brazilian metropolitan markets.
- Filtering properties by bedroom count and maximum total monthly cost to identify budget-friendly rentals.
- Ingesting active listing IDs to query detailed property data through downstream endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/quintoandar-com-br/search-listings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"location": "sao-paulo-sp-brasil"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bedrooms` | number | No | Optional minimum bedroom count (1 to 4); the site returns listings with this many bedrooms or more. |
| `limit` | number | No | Maximum listings to return from the page (default 24). |
| `location` | string | No | QuintoAndar city, neighborhood, or street slug (e.g. sao-paulo-sp-brasil, pinheiros-sao-paulo-sp-brasil, rua-senador-cesar-lacerda-vergueiro-sumarezinho-sao-paulo-sp-brasil). Pattern: ^[a-z0-9]+(?:-[a-z0-9]+)*$. |
| `max_price` | number | No | Optional maximum price in BRL: the sale price in sale mode, the total monthly cost (rent plus fees) in rent mode. |
| `min_price` | number | No | Optional minimum price in BRL: the sale price in sale mode, the total monthly cost (rent plus fees) in rent mode. |
| `mode` | string | No | Transaction mode: rent or sale (default rent). |
| `property_type` | string | No | Optional property type filter. |
| `url` | string | No | Full QuintoAndar /alugar/imovel/ or /comprar/imovel/ search URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "BRL",
  "listings": [
    {
      "amenities": [
        "QUARTOS_E_CORREDORES_COM_PORTAS_AMPLAS"
      ],
      "area_sqm": 75,
      "bathrooms": 2,
      "bedrooms": 2,
      "city": "São Paulo",
      "condo_iptu": 0,
      "cover_image_url": "https://www.quintoandar.com.br/img/xlg/original895745415-850.5622103371786IMG9332.jpeg",
      "for_rent": true,
      "for_sale": true,
      "id": "895745415",
      "installations": [
        "CORRIMAO"
      ],
      "is_furnished": false,
      "is_primary_market": false,
      "listing_tags": [
        "NEW_AD"
      ],
      "neighbourhood": "Jardim Ponte Rasa",
      "parking_spots": 2,
      "photos_count": 12,
      "property_type": "Casa",
      "region_name": "Ponte Rasa",
      "rent_price": 1600,
      "rental_yield": 0.0037,
      "sale_price": 450000,
      "short_description": "Casa à venda com 2 quartos.",
      "street": "Rua Francisco Batista Rios",
      "total_cost": 1668,
      "url": "https://www.quintoandar.com.br/imovel/895745415/alugar"
    }
  ],
  "location": {
    "city": "São Paulo",
    "lat": -23.55052,
    "lng": -46.633309,
    "name": "São Paulo",
    "neighborhood": null,
    "region_type": "REGION_CITY",
    "slug": "sao-paulo-sp-brasil",
    "state": "SP",
    "street": null
  },
  "mode": "rent",
  "returned": 24,
  "total": 74076,
  "url": "https://www.quintoandar.com.br/alugar/imovel/sao-paulo-sp-brasil"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | Currency code applied to all monetary amounts in the response, such as BRL. |
| `total` | Total number of listings matching the search criteria in the specified location. |
| `listings[].id` | Unique numeric identifier for the property listing on QuintoAndar. |
| `listings[].area_sqm` | Usable interior area of the property measured in square meters. |
| `listings[].rent_price` | Base monthly rental price in BRL, excluding condominium fees and taxes. |
| `listings[].total_cost` | Total estimated monthly cost in BRL, combining base rent, condo fees, and IPTU property taxes. |
| `listings[].sale_price` | Total asking price in BRL if the property is for sale, or null if only available for rent. |
| `listings[].rental_yield` | Estimated annual rental yield expressed as a decimal ratio, or null if unavailable. |
| `location.slug` | Canonical location identifier slug matched to the search request. |

### Notes

- Locations must be valid QuintoAndar slugs matching the pattern of hyphen-separated lowercase words; query [quintoandar-com-br/list-cities](list-cities.md) to verify city coverage and avoid not_found errors.
- The mode parameter toggles between rent and sale; in rent mode, price filters apply to total monthly cost, while in sale mode they apply to the property purchase price.
- The limit parameter controls the number of items returned in the listings array and defaults to 24.
- To retrieve complete media assets, floor plans, and agent contact details for an item, pass listings[].id to [quintoandar-com-br/get-listing](get-listing.md).
- Data comes from QuintoAndar Brazil Real Estate and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/quintoandar-com-br/search-listings.json`](../../../catalog/models/quintoandar-com-br/search-listings.json) · Store page: https://www.sandbase.ai/model/quintoandar-com-br/search-listings
