# Funda Search Listings API: pricing, parameters and code examples

`funda-nl/search-listings` · data API · Funda · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/funda.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=funda-nl%2Fsearch-listings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find Dutch homes for sale or rent in a place, monitor new listings, or check recent sales; follow up with get_listing for the full detail of one result.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=funda-nl%2Fsearch-listings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=funda-nl%2Fsearch-listings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "funda-nl/search-listings", "areas": ["amsterdam"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('funda-nl/search-listings', {'areas': ['amsterdam']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("funda-nl/search-listings", {
  "areas": [
    "amsterdam"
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
	result, err := c.Run(ctx, "funda-nl/search-listings", sandbase.Params{
		"areas": []any{"amsterdam"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/funda-nl/search-listings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A funda.nl search URL (https://www.funda.nl/zoeken/koop?... or /zoeken/huur?...) to read as-is, with every filter it carries. Use instead of areas and the filter fields.  |
| `page` | number |  | Result page, 15 listings per page.  |
| `sort` | string |  | Order of results; Funda's default is relevance.  |
| `areas` | array |  | Places to search, as Funda names them in its search URLs: a city or village (amsterdam, den-haag, 's-hertogenbosch), a municipality (gemeente-amsterdam), a province (provincie-utrecht), a neighbourhood…  |
| `price_max` | number |  | Highest asking price in EUR (rent: per month).  |
| `price_min` | number |  | Lowest asking price in EUR (rent: per month).  |
| `object_type` | array |  | Limit to houses and/or apartments.  |
| `availability` | array |  | available, negotiations (under bid or option) and/or unavailable (sold or rented). Funda's default is available and negotiations.  |
| `bedrooms_min` | number |  | Bedrooms min.  |
| `offering_type` | string |  | Homes for sale (buy, the default) or for rent.  |
| `floor_area_min` | number |  | Smallest living area in m².  |
| `published_within_days` | number |  | Only listings published in the last 1, 3, 5, 10 or 30 days.  |

## Details

This API returns residential property listings for sale or rent on Funda alongside total match counts and pagination metadata. It accepts location identifiers—such as cities, municipalities, or postcodes—combined with filters for price, property type, rooms, and availability, or a full Funda search URL.

### Use cases

- Find active properties for sale or rent in a specific Dutch city or neighbourhood.
- Monitor newly published listings within the last 1 to 30 days.
- Track recently sold or rented properties by filtering for unavailable listings.
- Export listing results directly from an existing web search URL generated on funda.nl.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/funda-nl/search-listings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"areas": ["amsterdam"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `areas` | array<string> | No | Places to search, as Funda names them in its search URLs: a city or village (amsterdam, den-haag, 's-hertogenbosch), a municipality (gemeente-amsterdam), a province (provincie-utrecht), a neighbourhood (amsterdam/geuzenhofbuurt) or a postcode (1056, 1056jw). Plain names are lowercased and spaces become hyphens. |
| `availability` | array<string> | No | available, negotiations (under bid or option) and/or unavailable (sold or rented). Funda's default is available and negotiations. |
| `bedrooms_min` | number | No | Bedrooms min. |
| `floor_area_min` | number | No | Smallest living area in m². |
| `object_type` | array<string> | No | Limit to houses and/or apartments. |
| `offering_type` | string | No | Homes for sale (buy, the default) or for rent. |
| `page` | number | No | Result page, 15 listings per page. |
| `price_max` | number | No | Highest asking price in EUR (rent: per month). |
| `price_min` | number | No | Lowest asking price in EUR (rent: per month). |
| `published_within_days` | number | No | Only listings published in the last 1, 3, 5, 10 or 30 days. |
| `sort` | string | No | Order of results; Funda's default is relevance. |
| `url` | string | No | A funda.nl search URL (https://www.funda.nl/zoeken/koop?... or /zoeken/huur?...) to read as-is, with every filter it carries. Use instead of areas and the filter fields. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "areas": [
    {
      "id": "amsterdam",
      "name": "Amsterdam",
      "type": "city"
    }
  ],
  "count": 15,
  "listings": [
    {
      "address": {
        "city": "Amsterdam",
        "house_number": "47",
        "house_number_suffix": null,
        "municipality": "Amsterdam",
        "neighbourhood": "Nieuw-Sloten-Zuidwest",
        "postal_code": "1066WH",
        "province": "Noord-Holland",
        "street": "Schaarbeekstraat",
        "wijk": "Sloten/Nieuw-Sloten"
      },
      "agent": {
        "association": "NVM",
        "id": 24704,
        "name": "Bleij Makelaardij",
        "url": "https://www.funda.nl/makelaar/24704-bleij-makelaardij/"
      },
      "bedrooms": 4,
      "construction_type": "resale",
      "energy_label": "A",
      "global_id": 8269766,
      "id": "44614129",
      "living_area_m2": 156,
      "object_type": "house",
      "offering_type": "buy",
      "photo_count": 12,
      "plot_area_m2": 119,
      "price": 795000,
      "price_condition": "kosten_koper",
      "promo_text": "Heerlijk ruim, licht en luxe woonhuis in rustige woonomgeving",
      "published_at": "2026-12-25T09:24:00.5508514+01:00",
      "rooms": 6,
      "status": "available",
      "url": "https://www.funda.nl/detail/koop/amsterdam/huis-schaarbeekstraat-47/44614129/"
    }
  ],
  "observed_at_ms": 1798442339618,
  "offering_type": "buy",
  "page": 1,
  "page_size": 15,
  "source_url": "https://www.funda.nl/zoeken/koop/?selected_area=amsterdam",
  "total": 5921
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of properties matching the search criteria across all pages. |
| `listings[].id` | Unique Funda listing identifier string. |
| `listings[].price` | Asking price as an integer in EUR (total purchase price or monthly rent). |
| `listings[].status` | Current listing state, such as available, negotiations, or unavailable. |
| `listings[].address.postal_code` | Dutch postal code in standard four-digit and two-letter format (e.g., 1066WH). |
| `listings[].living_area_m2` | Total usable interior living area measured in square meters. |
| `listings[].plot_area_m2` | Total outdoor land plot area in square meters, or null for apartments. |
| `listings[].published_at` | ISO 8601 timestamp with time zone offset indicating when the listing was published. |
| `listings[].agent.name` | Name of the real estate brokerage representing the listing. |

### Notes

- Results are paginated with a fixed page size of 15 listings; request further results by incrementing the page parameter.
- The areas array expects lowercase identifiers with hyphens in place of spaces, such as amsterdam, den-haag, or postcode strings.
- Passing a search link into url overrides individual filter parameters and reads all filter states encoded in that link.
- To retrieve full property descriptions, features, and media for a specific result, pass the listing id to [funda-nl/get-listing](get-listing.md).
- Data comes from Funda and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/funda-nl/search-listings.json`](../../../catalog/models/funda-nl/search-listings.json) · Store page: https://www.sandbase.ai/model/funda-nl/search-listings
