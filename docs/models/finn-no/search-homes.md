# FINN.no Search Homes API: pricing, parameters and code examples

`finn-no/search-homes` · data API · FINN.no · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/finn-no.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=finn-no%2Fsearch-homes#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Finding apartments and houses to buy or rent in Norway, comparing asking prices, or following recently sold homes (sale_status sold_last3_days).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=finn-no%2Fsearch-homes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=finn-no%2Fsearch-homes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "finn-no/search-homes", "listing_type": "for_sale"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('finn-no/search-homes', {'listing_type': 'for_sale'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("finn-no/search-homes", {
  "listing_type": "for_sale"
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
	result, err := c.Run(ctx, "finn-no/search-homes", sandbase.Params{
		"listing_type": "for_sale",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/finn-no/search-homes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based. FINN serves at most 50 pages per search; narrow the filters to go further.  |
| `sort` | string |  | Default newest. price sorts by asking price or rent. closest needs a radius.  |
| `query` | string |  | Free text, e.g. a street name or takterrasse. Put the place in locations.  |
| `latitude` | number |  | Centre of a radius search; needs longitude and radius_km.  |
| `locations` | array |  | FINN place codes, up to 10; results match any of them. Counties: 0.22042 Agder, 0.20003 Akershus, 0.20007 Buskerud, 0.20020 Finnmark, 0.22034 Innlandet, 0.20015 Møre og Romsdal, 0.20018 Nordland, 0.20061 Oslo, 0.20012…  |
| `longitude` | number |  | Centre of a radius search, e.g. 10.75.  |
| `max_price` | number |  | NOK, inclusive: asking price for sale, monthly rent to rent.  |
| `min_price` | number |  | NOK, inclusive: asking price for sale, monthly rent to rent.  |
| `new_build` | boolean |  | For sale only: true for new builds, false for existing homes.  |
| `ownership` | string |  | For sale only.  |
| `radius_km` | number |  | Radius around latitude and longitude, in kilometres.  |
| `furnishing` | string |  | To rent only.  |
| `max_area_m2` | number |  | Square metres.  |
| `min_area_m2` | number |  | Square metres.  |
| `sale_status` | string |  | For sale only.  |
| `listing_type` | string | yes | Which FINN market to search.  |
| `min_bedrooms` | number |  | At least this many.  |
| `property_types` | array |  | Results match any. farm and apartment_building only for sale; cabin, studio and shared_room only to rent.  |
| `animals_allowed` | boolean |  | To rent only: true keeps homes that allow pets.  |
| `published_today` | boolean |  | true keeps only listings published today.  |
| `max_construction_year` | number |  | For sale only.  |
| `min_construction_year` | number |  | For sale only.  |

## Details

This API searches real estate listings for sale or rent on FINN.no in Norway. It accepts geographical filters, price ranges, property types, and listing attributes, returning structured results with basic property details and media links. Responses contain up to 50 listing summaries per page along with pagination metadata.

### Use cases

- Monitor newly published or recently sold residential properties across specific Norwegian municipalities.
- Aggregate asking prices, total acquisition costs, and shared monthly fees to benchmark local real estate markets.
- Filter rental housing by pet policies, furnished status, and monthly rent within a specific radius.
- Retrieve core property IDs and URLs to fetch full floor plans and descriptions using the listing endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/finn-no/search-homes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listing_type": "for_sale"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `animals_allowed` | boolean | No | To rent only: true keeps homes that allow pets. |
| `furnishing` | string | No | To rent only. |
| `latitude` | number | No | Centre of a radius search; needs longitude and radius_km. |
| `listing_type` | string | Yes | Which FINN market to search. |
| `locations` | array<string> | No | FINN place codes, up to 10; results match any of them. Counties: 0.22042 Agder, 0.20003 Akershus, 0.20007 Buskerud, 0.20020 Finnmark, 0.22034 Innlandet, 0.20015 Møre og Romsdal, 0.20018 Nordland, 0.20061 Oslo, 0.20012 Rogaland, 0.20506 Svalbard, 0.20009 Telemark, 0.20019 Troms, 0.20016 Trøndelag, 0.20008 Vestfold, 0.22046 Vestland, 0.20002 Østfold. Municipalities and districts (e.g. 1.20061.20507 for Bygdøy - Frogner) come from filter_values. Not combinable with a radius. |
| `longitude` | number | No | Centre of a radius search, e.g. 10.75. |
| `max_area_m2` | number | No | Square metres. |
| `max_construction_year` | number | No | For sale only. |
| `max_price` | number | No | NOK, inclusive: asking price for sale, monthly rent to rent. |
| `min_area_m2` | number | No | Square metres. |
| `min_bedrooms` | number | No | At least this many. |
| `min_construction_year` | number | No | For sale only. |
| `min_price` | number | No | NOK, inclusive: asking price for sale, monthly rent to rent. |
| `new_build` | boolean | No | For sale only: true for new builds, false for existing homes. |
| `ownership` | string | No | For sale only. |
| `page` | number | No | 1-based. FINN serves at most 50 pages per search; narrow the filters to go further. |
| `property_types` | array<string> | No | Results match any. farm and apartment_building only for sale; cabin, studio and shared_room only to rent. |
| `published_today` | boolean | No | true keeps only listings published today. |
| `query` | string | No | Free text, e.g. a street name or takterrasse. Put the place in locations. |
| `radius_km` | number | No | Radius around latitude and longitude, in kilometres. |
| `sale_status` | string | No | For sale only. |
| `sort` | string | No | Default newest. price sorts by asking price or rent. closest needs a radius. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "currency": "NOK",
  "next_page": 2,
  "observed_at_ms": 1798436934679,
  "page": 1,
  "page_count": 50,
  "results": [
    {
      "agency": "EIE eiendomsmegling Råholt",
      "area_m2": 67,
      "area_name": null,
      "area_to_m2": null,
      "bedrooms": 2,
      "bedrooms_to": null,
      "furnishing": null,
      "labels": [],
      "listed_at_ms": 1798434231000,
      "listing_id": 483060030,
      "listing_type": "for_sale",
      "location": "Gartnersvingen 4 D, Maura",
      "ownership": "Selveier",
      "photos": [
        "https://images.finncdn.no/dynamic/default/2026/12/vertical-2/18/0/483/060/030_bf32c08d-1e42-4983-98da-2fcc69e79e22.jpg"
      ],
      "plot_m2": 12794,
      "price_nok": 3350000,
      "price_to_nok": null,
      "project": false,
      "property_type": "Leilighet",
      "shared_cost_nok": 2572,
      "status": "available",
      "title": "Lys & trivelig 3-roms selveier fra 2020 | Balkong på 15 kvm | Carport med elbillader | Attraktiv beliggenhet i Maura!",
      "total_price_nok": 3451180,
      "total_price_to_nok": null,
      "url": "https://www.finn.no/realestate/homes/ad.html?finnkode=483060030",
      "viewing_times": [
        "2027-01-06T15:30:00.000Z"
      ]
    }
  ],
  "total_count": 18527
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].listing_id` | Unique numeric identifier for the FINN real estate listing. |
| `results[].url` | Full web address pointing to the listing on FINN.no. |
| `results[].price_nok` | Base asking price or monthly rental price in Norwegian kroner (NOK). |
| `results[].total_price_nok` | Total price in NOK including shared debt and purchase-associated costs. |
| `results[].shared_cost_nok` | Monthly shared maintenance or housing association fee in NOK. |
| `results[].area_m2` | Primary usable floor area of the property in square metres. |
| `results[].bedrooms` | Count of bedrooms included in the property. |
| `results[].ownership` | Legal ownership model in Norway, such as Selveier (freehold) or Andel (housing cooperative share). |
| `results[].viewing_times[]` | Scheduled open house dates and start times formatted as ISO 8601 UTC strings. |
| `results[].photos[]` | Direct URLs to image assets hosted on FINN CDN. |

### Notes

- Pagination is 1-based and restricted to at most 50 pages (2,500 listings) per search; queries exceeding this limit must be subdivided with stricter filters.
- Location filtering accepts up to 10 FINN location codes but cannot be combined with latitude, longitude, and radius parameters; lookup codes via [finn-no/filter-values](filter-values.md).
- Passing an invalid location code or an unsupported filter option results in an error rather than an empty or broader result set.
- Detailed descriptions, comprehensive cost breakdowns, and floor plans are not included in search summaries and must be retrieved via [finn-no/listing](listing.md).
- Data comes from FINN.no and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/finn-no/search-homes.json`](../../../catalog/models/finn-no/search-homes.json) · Store page: https://www.sandbase.ai/model/finn-no/search-homes
