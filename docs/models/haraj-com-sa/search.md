# Haraj Ad Search API: pricing, parameters and code examples

`haraj-com-sa/search` · data API · Haraj · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/haraj.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=haraj-com-sa%2Fsearch#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Finding or pricing used vehicles, motorcycles, goods, property, services or business offers in Saudi Arabia.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=haraj-com-sa%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=haraj-com-sa%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "haraj-com-sa/search", "category": "كامري", "city": "جده"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('haraj-com-sa/search', {'category': 'كامري', 'city': 'جده'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("haraj-com-sa/search", {
  "category": "كامري",
  "city": "جده"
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
	result, err := c.Run(ctx, "haraj-com-sa/search", sandbase.Params{
		"category": "كامري",
		"city": "جده",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/haraj-com-sa/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | One of Haraj's own city or region names, exactly, in Arabic: الرياض Riyadh, جده Jeddah, مكه Makkah, المدينة Madinah, الشرقيه Eastern Region, الدمام Dammam, القصيم Qassim, أبها Abha, تبوك Tabuk. filter_values with…  |
| `page` | number |  | Page, from 1. At most 50 for a category, 20 with query, price or sort newest, 1 for job categories.  |
| `sort` | string |  | relevance (default with query) or newest first. Without sort, a category comes in Haraj's own order. The order can shift between calls, so an ad can repeat or be missed across pages; newest shifts least.  |
| `query` | string |  | Words to look for, normally in Arabic, e.g. كامري فل كامل. Put city, year and price in their own fields. At least one of query and category is needed.  |
| `category` | string |  | One of Haraj's own category names, exactly, in Arabic: دبابات motorcycles, دباب هوندا Honda motorcycles, تويوتا Toyota, كامري Camry, خدمات قانونية legal services, خدمات نظافة cleaning, مشاريع واستثمارات projects and…  |
| `max_price` | number |  | SAR, inclusive.  |
| `min_price` | number |  | SAR, inclusive. With a price limit, ads without a price field are left out; most car ads have none.  |
| `model_year` | number |  | Model year, e.g. 2019. Needs a car model or motorcycle make in category, not a car make: كامري, not تويوتا.  |

## Details

The Haraj Search API searches classified ads across Haraj using keywords, categories, cities, model years, and SAR price boundaries. Each request requires at least a `query` or an exact Arabic `category` name. It returns approximately 20 listings per page with ad descriptions, publication timestamps, seller information, and vehicle metadata.

### Use cases

- Track asking prices for used cars and motorcycles across specific Saudi Arabian cities.
- Monitor newly published listings for real estate or consumer electronics in specific regions.
- Locate commercial equipment, services, and investment opportunities advertised on Haraj.
- Identify active sellers and their public ad listings within a selected category.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/haraj-com-sa/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "كامري", "city": "جده"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | One of Haraj's own category names, exactly, in Arabic: دبابات motorcycles, دباب هوندا Honda motorcycles, تويوتا Toyota, كامري Camry, خدمات قانونية legal services, خدمات نظافة cleaning, مشاريع واستثمارات projects and investments, وظائف jobs. filter_values finds the others by English or Arabic name. |
| `city` | string | No | One of Haraj's own city or region names, exactly, in Arabic: الرياض Riyadh, جده Jeddah, مكه Makkah, المدينة Madinah, الشرقيه Eastern Region, الدمام Dammam, القصيم Qassim, أبها Abha, تبوك Tabuk. filter_values with filter city lists all. |
| `max_price` | number | No | SAR, inclusive. |
| `min_price` | number | No | SAR, inclusive. With a price limit, ads without a price field are left out; most car ads have none. |
| `model_year` | number | No | Model year, e.g. 2019. Needs a car model or motorcycle make in category, not a car make: كامري, not تويوتا. |
| `page` | number | No | Page, from 1. At most 50 for a category, 20 with query, price or sort newest, 1 for job categories. |
| `query` | string | No | Words to look for, normally in Arabic, e.g. كامري فل كامل. Put city, year and price in their own fields. At least one of query and category is needed. |
| `sort` | string | No | relevance (default with query) or newest first. Without sort, a category comes in Haraj's own order. The order can shift between calls, so an ad can repeat or be missed across pages; newest shifts least. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 19,
  "currency": "SAR",
  "left_out": 2,
  "next_page": 2,
  "observed_at_ms": 1798476439103,
  "page": 1,
  "results": [
    {
      "car": {
        "condition": "used",
        "four_wheel_drive": null,
        "fuel": "gasoline",
        "gearbox": "auto",
        "mileage_thousand_km": 289,
        "model_year": 2011,
        "offer": "sell",
        "trims": []
      },
      "categories": [
        "حراج السيارات"
      ],
      "city": "جده",
      "comment_count": 0,
      "contacts_masked": false,
      "listing_id": 195693948,
      "neighborhood": "الصالحية",
      "photo_count": 0,
      "price_sar": null,
      "price_text": null,
      "published_at": "2026-12-28T16:36:26Z",
      "seller_name": "ese0alswa",
      "text": "السلام عليكم ورحمة الله وبركاته \n\nكامري 2011\n\nفل كامل \n\nجنوط \nفتحه\nبلوتوث \nمثبت سرعه\n\nالبدي رش متفرق ورش طبق الوكاله سياره لون واحد كامله\n\nالمحركات شرط لانقص...",
      "title": "كامري",
      "town": "جده",
      "updated_at": "2026-12-28T16:36:26Z",
      "url": "https://haraj.com.sa/11195693948/"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of listings returned on the current results page. |
| `left_out` | The number of ads returned by Haraj's backend that were excluded because they failed the requested city, model year, or price filters. |
| `next_page` | The integer page number for the next set of results, or null if there are no more pages. |
| `results[].listing_id` | The unique numeric identifier of the ad on Haraj. |
| `results[].price_sar` | The numeric asking price in Saudi Riyals (SAR), or null if the seller did not specify one. |
| `results[].published_at` | The ISO 8601 UTC timestamp indicating when the ad was originally posted. |
| `results[].car.mileage_thousand_km` | The vehicle odometer reading represented in thousands of kilometers. |
| `results[].car.model_year` | The four-digit manufacturing model year of the advertised vehicle. |
| `results[].seller_name` | The public username of the account that posted the listing. |
| `results[].url` | The direct public web address for the ad on Haraj. |

### Notes

- `category` and `city` parameters require Haraj's exact Arabic strings; valid names can be retrieved via [haraj-com-sa/filter-values](filter-values.md).
- Invalid categories, unknown cities, or login-restricted job categories return an API error rather than an empty results list.
- Setting `min_price` or `max_price` excludes ads where the seller omitted a price, which applies to a large portion of vehicle ads.
- For complete image galleries, user comments, and active bids on an individual ad, use [haraj-com-sa/listing](listing.md).
- Data comes from Haraj and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/haraj-com-sa/search.json`](../../../catalog/models/haraj-com-sa/search.json) · Store page: https://www.sandbase.ai/model/haraj-com-sa/search
