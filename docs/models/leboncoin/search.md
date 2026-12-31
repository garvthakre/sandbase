# Leboncoin Classifieds Search API: pricing, parameters and code examples

`leboncoin/search` · data API · Leboncoin · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/leboncoin.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=leboncoin%2Fsearch#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Finding second-hand goods, used cars, homes to buy or rent, commercial premises or businesses for sale in France, comparing asking prices, or following new listings (sort newest).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=leboncoin%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=leboncoin%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "leboncoin/search", "city": "Lyon", "query": "vélo électrique"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('leboncoin/search', {'city': 'Lyon', 'query': 'vélo électrique'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("leboncoin/search", {
  "city": "Lyon",
  "query": "vélo électrique"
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
	result, err := c.Run(ctx, "leboncoin/search", sandbase.Params{
		"city": "Lyon",
		"query": "vélo électrique",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/leboncoin/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | One town by its exact French name with accents, e.g. Lyon or Saint-Étienne; add zipcode for one district. No postcode here.  |
| `page` | number |  | 1-based, 35 results per page; pages past 19 are refused by the site, so narrow the filters to go further.  |
| `sort` | string |  | Default relevance. newest sorts by refreshed_at; the promoted results the site puts first do not follow the sort.  |
| `query` | string |  | Keywords as typed into the site's search box, in French, e.g. vélo électrique. Put place, price and category in their own fields.  |
| `zipcode` | string |  | Five-digit postcode, alone or with city, e.g. "69003". Pattern: ^[0-9]{5}$.  |
| `latitude` | number |  | Centre of a radius search; needs longitude and radius_km.  |
| `longitude` | number |  | Centre of a radius search, e.g. 4.84.  |
| `max_price` | number |  | Euros, inclusive; monthly rent for rentals.  |
| `min_price` | number |  | Euros, inclusive; monthly rent for rentals.  |
| `radius_km` | number |  | Radius around latitude and longitude, in kilometres.  |
| `region_id` | number |  | One region (the site keeps the pre-2016 regions): 1 Alsace, 2 Aquitaine, 3 Auvergne, 4 Basse-Normandie, 5 Bourgogne, 6 Bretagne, 7 Centre, 8 Champagne-Ardenne, 9 Corse, 10 Franche-Comté, 11 Haute-Normandie, 12…  |
| `department` | string |  | One mainland department number, 01 to 95, e.g. "69" for Rhône. For Corsica and overseas use region_id.  |
| `category_id` | number |  | Vehicles: 2 Voitures, 3 Motos, 4 Caravaning, 5 Utilitaires, 6 Équipement auto, 44 Équipement moto, 7 Nautisme, 106 Poids lourds, 105 Tracteurs. Property: 8 Immobilier (all), 9 Ventes immobilières, 10 Locations, 11…  |
| `seller_type` | string |  | Keep only private sellers or only businesses.  |

## Details

This API searches active classified listings on Leboncoin across France and returns 35 results per page, including titles, prices, categories, locations, seller types, attributes, and image URLs. Every request requires at least a text query, a category ID, or a location parameter. Only one type of location filter can be applied per search.

### Use cases

- Track newly posted used vehicles, electronics, or furniture by sorting results by newest.
- Monitor asking prices and square footage for residential or commercial real estate in specific French municipalities.
- Source inventory from private sellers within a defined kilometer radius around specific coordinates.
- Aggregate market price benchmarks for second-hand items within a specific category and price range.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/leboncoin/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"city": "Lyon", "query": "vélo électrique"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_id` | number | No | Vehicles: 2 Voitures, 3 Motos, 4 Caravaning, 5 Utilitaires, 6 Équipement auto, 44 Équipement moto, 7 Nautisme, 106 Poids lourds, 105 Tracteurs. Property: 8 Immobilier (all), 9 Ventes immobilières, 10 Locations, 11 Colocations, 13 Bureaux & Commerces (commercial premises and businesses, to rent or for sale), 12 Locations saisonnières. Electronics: 14 Électronique (all), 15 Ordinateurs, 83 Accessoires informatique, 16 Photo, audio & vidéo, 17 Téléphones & Objets connectés, 82 Tablettes & Liseuses, 43 Consoles, 84 Jeux vidéo. Home: 18 Maison & Jardin (all), 19 Ameublement, 20 Électroménager, 39 Décoration, 21 Bricolage, 52 Jardin & Plantes. Fashion: 72 Mode (all), 22 Vêtements, 53 Chaussures, 47 Accessoires & Bagagerie, 42 Montres & Bijoux. Family: 79 Famille (all), 23 Équipement bébé, 80 Mobilier enfant. Leisure: 24 Loisirs (all), 55 Vélos, 85 Équipements vélos, 29 Sport & Plein air, 27 Livres, 26 CD - Musique, 30 Instruments de musique, 40 Collection, 89 Antiquités, 41 Jeux & Jouets, 48 Vins & Gastronomie. Other: 28 Animaux, 33 Offres d'emploi, 56 Matériel professionnel (all), 57 Matériel agricole, 31 Services (all), 38 Autres. A result's category_id also works. |
| `city` | string | No | One town by its exact French name with accents, e.g. Lyon or Saint-Étienne; add zipcode for one district. No postcode here. |
| `department` | string | No | One mainland department number, 01 to 95, e.g. "69" for Rhône. For Corsica and overseas use region_id. |
| `latitude` | number | No | Centre of a radius search; needs longitude and radius_km. |
| `longitude` | number | No | Centre of a radius search, e.g. 4.84. |
| `max_price` | number | No | Euros, inclusive; monthly rent for rentals. |
| `min_price` | number | No | Euros, inclusive; monthly rent for rentals. |
| `page` | number | No | 1-based, 35 results per page; pages past 19 are refused by the site, so narrow the filters to go further. |
| `query` | string | No | Keywords as typed into the site's search box, in French, e.g. vélo électrique. Put place, price and category in their own fields. |
| `radius_km` | number | No | Radius around latitude and longitude, in kilometres. |
| `region_id` | number | No | One region (the site keeps the pre-2016 regions): 1 Alsace, 2 Aquitaine, 3 Auvergne, 4 Basse-Normandie, 5 Bourgogne, 6 Bretagne, 7 Centre, 8 Champagne-Ardenne, 9 Corse, 10 Franche-Comté, 11 Haute-Normandie, 12 Ile-de-France, 13 Languedoc-Roussillon, 14 Limousin, 15 Lorraine, 16 Midi-Pyrénées, 17 Nord-Pas-de-Calais, 18 Pays de la Loire, 19 Picardie, 20 Poitou-Charentes, 21 Provence-Alpes-Côte d'Azur, 22 Rhône-Alpes, 23 Guadeloupe, 24 Martinique, 25 Guyane, 26 Réunion. |
| `seller_type` | string | No | Keep only private sellers or only businesses. |
| `sort` | string | No | Default relevance. newest sorts by refreshed_at; the promoted results the site puts first do not follow the sort. |
| `zipcode` | string | No | Five-digit postcode, alone or with city, e.g. "69003". Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 35,
  "currency": "EUR",
  "next_page": 2,
  "observed_at_ms": 1798333092623,
  "page": 1,
  "page_count": 19,
  "page_size": 35,
  "query": "vélo électrique",
  "results": [
    {
      "attributes": [
        {
          "key": "type_real_estate_sale",
          "name": "Type de vente",
          "value": "Ancien"
        }
      ],
      "category": "Ventes immobilières",
      "category_id": 9,
      "listing_id": 3317921179,
      "location": {
        "city": "Lyon",
        "department": "Rhône",
        "department_id": "69",
        "district": "Villette",
        "region": "Rhône-Alpes",
        "region_id": "22",
        "zipcode": "69003"
      },
      "photos": [
        "https://img.leboncoin.fr/api/v1/lbcpb1/images/a2/ab/5a/a2ab5ab09bef75d0b4c7a9327a60e03870be712c.jpg?rule=ad-large"
      ],
      "price_eur": 329000,
      "promoted": true,
      "published_at": "2026-11-26 02:03:27",
      "refreshed_at": "2026-12-26 11:53:54",
      "seller_name": "MATHIEU GUERIN IMMOBILIER",
      "seller_type": "pro",
      "title": "Appartement 3 pièces 66 m²",
      "transaction_status": null,
      "url": "https://www.leboncoin.fr/ad/ventes_immobilieres/3317921179"
    }
  ],
  "total_count": 1377
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].listing_id` | Unique numerical identifier for the listing on Leboncoin. |
| `results[].title` | Headline of the listing as entered by the seller. |
| `results[].price_eur` | Asking price in euros (EUR), representing the total sale price or monthly rent. |
| `results[].seller_type` | Type of seller posting the ad, typically "private" for individuals or "pro" for registered businesses. |
| `results[].location.zipcode` | Five-digit French postal code corresponding to the listing location. |
| `results[].published_at` | Timestamp of original publication in "YYYY-MM-DD HH:MM:SS" format. |
| `results[].refreshed_at` | Timestamp when the listing was last updated or refreshed in "YYYY-MM-DD HH:MM:SS" format. |
| `results[].attributes[].value` | Human-readable value of a structured product or property attribute, such as surface area or bike type. |
| `results[].photos[]` | Direct URL to an image uploaded by the seller for the listing. |
| `total_count` | Total number of active listings matching the search criteria. |

### Notes

- Pagination is 1-based and restricted to a maximum of 19 pages (665 listings); apply tighter price ranges or categories to access listings beyond this ceiling.
- Requests must provide at least one filter (`query`, `category_id`, or a location) and must not mix multiple location types (`city`, `department`, `region_id`, `zipcode`, or coordinate radius).
- Unsupported or misconfigured filters return an error response rather than broadening the query.
- Full listing descriptions are not included in search results and must be retrieved using [leboncoin/listing](listing.md).
- Data comes from Leboncoin and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/leboncoin/search.json`](../../../catalog/models/leboncoin/search.json) · Store page: https://www.sandbase.ai/model/leboncoin/search
