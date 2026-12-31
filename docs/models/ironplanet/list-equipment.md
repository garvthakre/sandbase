# IronPlanet Equipment Listings API: pricing, parameters and code examples

`ironplanet/list-equipment` · data API · IronPlanet · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ironplanet.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ironplanet%2Flist-equipment#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse or filter equipment for sale by category or make; discover filter values via `include_facets`; paginate with `continuation`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ironplanet%2Flist-equipment#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ironplanet%2Flist-equipment#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ironplanet/list-equipment", "category_slug": "Excavators"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ironplanet/list-equipment', {'category_slug': 'Excavators'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ironplanet/list-equipment", {
  "category_slug": "Excavators"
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
	result, err := c.Run(ctx, "ironplanet/list-equipment", sandbase.Params{
		"category_slug": "Excavators",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ironplanet/list-equipment` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a pasted listing URL such as https://www.ironplanet.com/Excavators?c=3&sm=0&m=Bobcat; its slug and recognised query parameters are used.  |
| `make` | string |  | Make filter (`m`), e.g. `Bobcat`, `John Deere`.  |
| `sort` | string |  | Sort key as the site encodes it: `bm asc` Best Match, `p asc`/`p desc` price, `d asc` closest to the exit IP (not reproducible), `ad asc`/`ad desc` ending sooner/later, `yr desc` year (newest first).  |
| `type_id` | number |  | Sub-type id within the category (`t`), e.g. 12912 Tracked Excavator; discover via `include_facets`.  |
| `location` | string |  | Location code (`l2`): a country (`USA`, `CAN`, `MEX`) or country-region (`USA-TX`). Pattern: ^[A-Z]{2,3}(-[A-Z0-9]{2,3})?$.  |
| `page_size` | number |  | Items per page (`prows`).  |
| `marketplace` | string |  | Marketplace (`ms`): I IronPlanet, M Marketplace-E, T TruckPlanet, G GovPlanet, R Ritchie Bros. Auctioneers, S SalvageSale.  |
| `sale_format` | string |  | Buying format (`fp`): D any auction, A online auction, L on-site auction, S sealed auction, B Buy Now, M Make Offer.  |
| `year_bucket` | number |  | Model-year bucket (`yr`): 2020 = 2020 and newer, 2015 = 2015-2019, 2010 = 2010-2014, 2000 = 2000-2009, 1900 = before 2000.  |
| `continuation` | string |  | Continuation cursor: the `next_offset` of the previous page as a decimal string. Pattern: ^[0-9]{1,7}$.  |
| `price_bucket` | number |  | USD price bucket lower bound (`p_us`): -1 any USD price, 1000, 5000, 10000, 50000, 100000, 500000, 1000000.  |
| `category_slug` | string |  | Path segment of a category or make listing page, as in the site's URLs: `Excavators`, `Bobcat`, `Truck+Tractors`, `Skid+Steer+Loaders`, `Cat-Excavators`. Spaces are accepted and encoded as `+`. Pattern:…  |
| `include_facets` | boolean |  | Also return the page's facet links (type, buying format, make, location, year, price, marketplace) with counts.  |
| `ironclad_assurance` | boolean |  | Only items with (true) or without (false) IronClad Assurance (`ica`).  |

## Details

This API retrieves a page of equipment listings from IronPlanet based on a category or make slug, or an existing listing URL. Results contain item metadata such as prices, locations, operational hours, photos, and auction formats, with optional facet counts for available filters. Keyword-based searching is not directly supported and requires resolving search terms via a suggestion endpoint first.

### Use cases

- Retrieve active excavator listings to compare equipment hours and price ranges.
- Filter industrial assets by location and buying format to identify immediate buy-now opportunities.
- Collect image URLs and technical features for inventory aggregation dashboards.
- Fetch category facet counts to dynamically populate filter menus on an equipment marketplace.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ironplanet/list-equipment" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category_slug": "Excavators"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_slug` | string | No | Path segment of a category or make listing page, as in the site's URLs: `Excavators`, `Bobcat`, `Truck+Tractors`, `Skid+Steer+Loaders`, `Cat-Excavators`. Spaces are accepted and encoded as `+`. Pattern: ^[A-Za-z0-9][A-Za-z0-9 +._&',()-]*$. |
| `continuation` | string | No | Continuation cursor: the `next_offset` of the previous page as a decimal string. Pattern: ^[0-9]{1,7}$. |
| `include_facets` | boolean | No | Also return the page's facet links (type, buying format, make, location, year, price, marketplace) with counts. |
| `ironclad_assurance` | boolean | No | Only items with (true) or without (false) IronClad Assurance (`ica`). |
| `location` | string | No | Location code (`l2`): a country (`USA`, `CAN`, `MEX`) or country-region (`USA-TX`). Pattern: ^[A-Z]{2,3}(-[A-Z0-9]{2,3})?$. |
| `make` | string | No | Make filter (`m`), e.g. `Bobcat`, `John Deere`. |
| `marketplace` | string | No | Marketplace (`ms`): I IronPlanet, M Marketplace-E, T TruckPlanet, G GovPlanet, R Ritchie Bros. Auctioneers, S SalvageSale. |
| `page_size` | number | No | Items per page (`prows`). |
| `price_bucket` | number | No | USD price bucket lower bound (`p_us`): -1 any USD price, 1000, 5000, 10000, 50000, 100000, 500000, 1000000. |
| `sale_format` | string | No | Buying format (`fp`): D any auction, A online auction, L on-site auction, S sealed auction, B Buy Now, M Make Offer. |
| `sort` | string | No | Sort key as the site encodes it: `bm asc` Best Match, `p asc`/`p desc` price, `d asc` closest to the exit IP (not reproducible), `ad asc`/`ad desc` ending sooner/later, `yr desc` year (newest first). |
| `type_id` | number | No | Sub-type id within the category (`t`), e.g. 12912 Tracked Excavator; discover via `include_facets`. |
| `url` | string | No | Alternatively a pasted listing URL such as https://www.ironplanet.com/Excavators?c=3&sm=0&m=Bobcat; its slug and recognised query parameters are used. |
| `year_bucket` | number | No | Model-year bucket (`yr`): 2020 = 2020 and newer, 2015 = 2015-2019, 2010 = 2010-2014, 2000 = 2000-2009, 1900 = before 2000. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "canonical_url": "https://www.ironplanet.com/Excavators",
  "category_slug": "Excavators",
  "items": [
    {
      "bid_count": null,
      "bid_url": "https://www.ironplanet.com/jsp/equip/bidPage.jsp?equipId=16442573",
      "buy_it_now": true,
      "buy_it_now_text": "Place Bid",
      "catalog_notes": null,
      "country_code": "USA",
      "currency": "USD",
      "equip_id": "16442573",
      "features": [
        "Enclosed Cab"
      ],
      "ironclad_assurance": true,
      "latitude": 35.3363,
      "location": "Arkansas",
      "longitude": -94.3712,
      "marketplace": "I",
      "marketplace_name": "IronPlanet",
      "meter": "2,222 hrs",
      "photo": "https://cdn.ironpla.net/i/23753/514/6acfbfef-5098-4242-ae2f-17f7db7a6d5c-nowater.jpg",
      "photo_large": "https://cdn.ironpla.net/i/23753/514/6acfbfef-5098-4242-ae2f-17f7db7a6d5c-full.jpg",
      "photo_thumb": "https://cdn.ironpla.net/i/23753/514/6acfbfef-5098-4242-ae2f-17f7db7a6d5c-small.jpg",
      "price_amount": 24000,
      "price_display": "US $24,000",
      "realm_id": 1,
      "registration_number": "73121",
      "sale_date": "Dec 28",
      "sale_format": "Online Auction",
      "seller_currency": "USD",
      "status_code": 31,
      "title": "2022 Volvo ECR88D Mini Excavator",
      "url": "https://www.ironplanet.com/for-sale/Excavators-2022-Volvo-ECR88D-Mini-Excavator-Arkansas/16442573"
    }
  ],
  "next_offset": 20,
  "observed_at_ms": 1798477543101,
  "offset": 0,
  "page_size": 20,
  "resolved": {
    "category_id": 3,
    "make": null
  },
  "source_url": "https://www.ironplanet.com/Excavators?sm=0&prows=20",
  "title": "Trackhoes & Excavators for Sale",
  "total": 4090
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category_slug` | The listing path segment used for the query, matching the category or manufacturer. |
| `canonical_url` | The normalized IronPlanet URL for the retrieved listing page. |
| `total` | The total number of available listings matching the applied filters. |
| `next_offset` | The integer offset to pass into the continuation parameter to fetch the next page of results. |
| `items[].equip_id` | The unique numerical string identifier assigned to the piece of equipment. |
| `items[].title` | The headline title of the equipment listing, usually containing the year, make, and model. |
| `items[].price_amount` | The numeric current bid or listing price in the designated currency. |
| `items[].meter` | The recorded usage reading for the equipment, typically expressed in operational hours. |
| `items[].features` | An array of strings noting key specifications, equipment attachments, or certification labels. |
| `items[].ironclad_assurance` | A boolean indicating whether the item has been inspected under the IronClad Assurance standard. |

### Notes

- To paginate through results, pass the value of `next_offset` into the `continuation` request parameter.
- Free-text keyword searches cannot be run directly; use [ironplanet/suggest](suggest.md) to map search terms to a valid category or make slug first.
- Check `canonical_url` and `resolved` in the response to confirm how the site handled spelling variations or redirected category slugs.
- Data comes from IronPlanet and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ironplanet/list-equipment.json`](../../../catalog/models/ironplanet/list-equipment.json) · Store page: https://www.sandbase.ai/model/ironplanet/list-equipment
