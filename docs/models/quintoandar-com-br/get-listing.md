# QuintoAndar Brazil Real Estate Property Details API: pricing, parameters and code examples

`quintoandar-com-br/get-listing` · data API · QuintoAndar Brazil Real Estate · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/quintoandar-brazil-real-estate.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=quintoandar-com-br%2Fget-listing#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting complete pricing, floor/room counts, amenities, address coordinates, and photos for a specific QuintoAndar property.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=quintoandar-com-br%2Fget-listing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=quintoandar-com-br%2Fget-listing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "quintoandar-com-br/get-listing", "listing_id": "893698455"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('quintoandar-com-br/get-listing', {'listing_id': '893698455'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("quintoandar-com-br/get-listing", {
  "listing_id": "893698455"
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
	result, err := c.Run(ctx, "quintoandar-com-br/get-listing", sandbase.Params{
		"listing_id": "893698455",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/quintoandar-com-br/get-listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full QuintoAndar /imovel/<id>/... listing URL.  |
| `mode` | string |  | Transaction context when looking up by listing_id: rent or sale (default rent).  |
| `listing_id` | string |  | Numeric QuintoAndar listing ID (e.g. 893698455). Pattern: ^[0-9]{5,15}$.  |

## Details

This API retrieves detailed data for a specific QuintoAndar real estate listing in Brazil. It returns financial breakdowns, property specs, geographic coordinates, building installations, and photo URLs. Requests require either a numeric listing ID or a full QuintoAndar property URL.

### Use cases

- Verify comprehensive monthly rental breakdowns including rent, condo fees, IPTU, and service charges.
- Extract exact latitude, longitude, and nearby public transit points for neighborhood mapping.
- Catalog interior amenities, room counts, and high-resolution photo URLs for property aggregation.
- Track active property availability, publication status, and listing prices across rental and sale markets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/quintoandar-com-br/get-listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listing_id": "893698455"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `listing_id` | string | No | Numeric QuintoAndar listing ID (e.g. 893698455). Pattern: ^[0-9]{5,15}$. |
| `mode` | string | No | Transaction context when looking up by listing_id: rent or sale (default rent). |
| `url` | string | No | Full QuintoAndar /imovel/<id>/... listing URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "accepts_pets": true,
  "address": {
    "city": "São Paulo",
    "country": "Brasil",
    "lat": -23.6045226,
    "lng": -46.6040834,
    "neighborhood": "Vila Nancy",
    "region": "Bosque da Saúde",
    "state": "SP",
    "state_name": "São Paulo",
    "street": "Rua Malvina Ferrara Samarone",
    "zip_code": "04279-035"
  },
  "amenities": [
    "Box"
  ],
  "area_sqm": 55,
  "availability_type": "FLEXIBLE",
  "bathrooms": 1,
  "bedrooms": 2,
  "condo_price": 730,
  "currency": "BRL",
  "description": "Em São Paulo, este apartamento reúne dois quartos, um banheiro e uma vaga de estacionamento. A piscina integra as instalações do condomínio, compondo a estru...",
  "display_id": "998455",
  "for_rent": true,
  "for_sale": true,
  "has_furniture": false,
  "home_protection": 43,
  "id": "893698455",
  "installations": [
    "Playground"
  ],
  "iptu": 3,
  "is_near_subway": true,
  "is_primary_market": false,
  "last_published_date": "2026-10-09T12:42:12.000Z",
  "parking_spaces": 1,
  "photos": [
    {
      "cover": true,
      "subtitle": "Sala",
      "url": "https://www.quintoandar.com.br/img/xlg/original893698455-0.12376600545682681MCD1391.jpg"
    }
  ],
  "places_nearby": [
    {
      "name": "Terminal Sacomã",
      "place_type": "BUS_TERMINAL_STATION"
    }
  ],
  "property_type": "Apartamento",
  "remarks": "Aos corretores: favor passar os dados para liberacao 24h antes da visita por favor!",
  "rent_price": 3360,
  "sale_price": 525000,
  "sale_type": "SECONDARY",
  "status": "publicado",
  "suites": 0,
  "tenant_service_fee": 87,
  "total_cost": 4223,
  "url": "https://www.quintoandar.com.br/imovel/893698455/alugar/apartamento-2-quartos-vila-nancy-sao-paulo"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier for the QuintoAndar property listing as a string. |
| `address.lat` | Latitude coordinate of the property location in decimal degrees. |
| `address.lng` | Longitude coordinate of the property location in decimal degrees. |
| `area_sqm` | Usable floor area of the property expressed in square meters. |
| `rent_price` | Monthly base rent amount in Brazilian Real (BRL). |
| `condo_price` | Monthly condominium/HOA maintenance fee in Brazilian Real (BRL). |
| `iptu` | Monthly municipal property tax (IPTU) in Brazilian Real (BRL). |
| `amenities[]` | List of internal property features, such as built-in closets, balconies, or shower enclosures. |
| `photos[].url` | Direct URL to a high-resolution photograph of the property. |
| `places_nearby[].place_type` | Standardized category code for a nearby point of interest, such as a transit station or hospital. |

### Notes

- Provide either `listing_id` (a 5-to-15 digit string) or a complete QuintoAndar listing `url`.
- When querying via `listing_id`, use `mode` to specify whether to retrieve `rent` (default) or `sale` details.
- To find listing IDs by location and filters before fetching full details, use [quintoandar-com-br/search-listings](search-listings.md).
- Data comes from QuintoAndar Brazil Real Estate and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/quintoandar-com-br/get-listing.json`](../../../catalog/models/quintoandar-com-br/get-listing.json) · Store page: https://www.sandbase.ai/model/quintoandar-com-br/get-listing
