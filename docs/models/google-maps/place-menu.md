# Google Maps Place Menus API: pricing, parameters and code examples

`google-maps/place-menu` · data API · Google Maps · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/google-maps.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=google-maps%2Fplace-menu#inspect)

**Price:** $0.01 per call · **Modes:** sync

Retrieve full restaurant menus, categories, dish descriptions, prices, and photo highlights using a Google place menu token.

## Pricing

- **$0.01 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=google-maps%2Fplace-menu#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=google-maps%2Fplace-menu#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "google-maps/place-menu", "place_menu_token": "ErUBCndBRERiV2VZZjNGNUplMFdVWi1xcnpXU0tNUHViVmZnX1RyZ1ptTWFwdDAxTDFTSnFsOExGZGV0Z2VFWXFUNUo0Zm9yN2VGUGE1eldsQ1dVR250cXV0RVdjcEx5MFctbmJjMGIwaE84ZjVVck9wWG9zTjFUNE5uQRIWZTkweGE2TWhxYXprMmctZW9ZR2hEdxoiQUhOMEU3R0FMX3NDR0k4dVdIMmJNRXpjVnZ1MHU0NngxUQ"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('google-maps/place-menu', {'place_menu_token': 'ErUBCndBRERiV2VZZjNGNUplMFdVWi1xcnpXU0tNUHViVmZnX1RyZ1ptTWFwdDAxTDFTSnFsOExGZGV0Z2VFWXFUNUo0Zm9yN2VGUGE1eldsQ1dVR250cXV0RVdjcEx5MFctbmJjMGIwaE84ZjVVck9wWG9zTjFUNE5uQRIWZTkweGE2TWhxYXprMmctZW9ZR2hEdxoiQUhOMEU3R0FMX3NDR0k4dVdIMmJNRXpjVnZ1MHU0NngxUQ'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("google-maps/place-menu", {
  "place_menu_token": "ErUBCndBRERiV2VZZjNGNUplMFdVWi1xcnpXU0tNUHViVmZnX1RyZ1ptTWFwdDAxTDFTSnFsOExGZGV0Z2VFWXFUNUo0Zm9yN2VGUGE1eldsQ1dVR250cXV0RVdjcEx5MFctbmJjMGIwaE84ZjVVck9wWG9zTjFUNE5uQRIWZTkweGE2TWhxYXprMmctZW9ZR2hEdxoiQUhOMEU3R0FMX3NDR0k4dVdIMmJNRXpjVnZ1MHU0NngxUQ"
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
	result, err := c.Run(ctx, "google-maps/place-menu", sandbase.Params{
		"place_menu_token": "ErUBCndBRERiV2VZZjNGNUplMFdVWi1xcnpXU0tNUHViVmZnX1RyZ1ptTWFwdDAxTDFTSnFsOExGZGV0Z2VFWXFUNUo0Zm9yN2VGUGE1eldsQ1dVR250cXV0RVdjcEx5MFctbmJjMGIwaE84ZjVVck9wWG9zTjFUNE5uQRIWZTkweGE2TWhxYXprMmctZW9ZR2hEdxoiQUhOMEU3R0FMX3NDR0k4dVdIMmJNRXpjVnZ1MHU0NngxUQ",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/google-maps/place-menu` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `gl` | string |  | Parameter defines the country to use for the Google Place Menu search. It's a two-letter country code. (e.g., us for the United States, uk for United Kingdom, or fr for France). Defaults to us. Head to the [Google…  |
| `hl` | string |  | Parameter defines the language to use for the Google Place Menu search. It's a two-letter language code. (e.g., en for English, es for Spanish, or fr for French). Defaults to en. Head to the [Google languages…  |
| `place_menu_token` | string | yes | Parameter defines the Google Place Menu Token. It is returned in the [Google Search API](https://serpapi.com/search-api) response as knowledge_graph.place_menu_token when searching for a restaurant or place that has a…  |

## Details

This endpoint provides structured menu data from Google Maps listings, including category breakdowns, individual item details, and featured dishes. Each query requires a place menu token typically extracted from a Google knowledge graph response. Optional country and language parameters configure the localized output.

### Use cases

- Extract food items, descriptions, and item prices for restaurant directory catalogs.
- Identify popular dishes and highlighted items across dining establishments.
- Collect dish photos and section groupings to analyze dining options.
- Verify third-party ordering providers linked to restaurant profiles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/google-maps/place-menu" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"place_menu_token": "ErUBCndBRERiV2VZZjNGNUplMFdVWi1xcnpXU0tNUHViVmZnX1RyZ1ptTWFwdDAxTDFTSnFsOExGZGV0Z2VFWXFUNUo0Zm9yN2VGUGE1eldsQ1dVR250cXV0RVdjcEx5MFctbmJjMGIwaE84ZjVVck9wWG9zTjFUNE5uQRIWZTkweGE2TWhxYXprMmctZW9ZR2hEdxoiQUhOMEU3R0FMX3NDR0k4dVdIMmJNRXpjVnZ1MHU0NngxUQ"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `place_menu_token` | string | Yes | Parameter defines the Google Place Menu Token. It is returned in the [Google Search API](https://serpapi.com/search-api) response as knowledge_graph.place_menu_token when searching for a restaurant or place that has a menu on Google. For example, search for [Via Carota](https://www.google.com/search?q=via+carota) on Google to find a place with a menu token. Example token: ErYBCndBTW4zLXlRRDZPVllZblBYc3l0YWw5bzVzVVJvWnZyWk8xRFlQN2lxRFBka0JVZDVMTDIzanV5WV9WU0hTb2ZBamgwNVVFb1NmNDJFdmhhajRnalhSU05jcUYxUUhrNWMwVkZxWUUtczY0VjdPX1prRWN1UEh5VRIXTDM0TGFvMl9FYjJva2RVUG01M1lvQTQaIkFKS0xGbUkySGRFXzh2RmhyR0RiRG9NcTdJb3J2UUswSGc |
| `gl` | string | No | Parameter defines the country to use for the Google Place Menu search. It's a two-letter country code. (e.g., us for the United States, uk for United Kingdom, or fr for France). Defaults to us. Head to the [Google countries page](https://serpapi.com/google-countries) for a full list of supported Google countries. |
| `hl` | string | No | Parameter defines the language to use for the Google Place Menu search. It's a two-letter language code. (e.g., en for English, es for Spanish, or fr for French). Defaults to en. Head to the [Google languages page](https://serpapi.com/google-languages) for a full list of supported Google languages. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "menu": {
    "categories": [
      {
        "items": [
          {
            "description": "Filled with sweet potatoes.",
            "extracted_price": 9.95,
            "image": "https://lh3.googleusercontent.com/food/APNMw1tvkZhY_HMi9dyLyL7GjqtvVIpn7pfTe-j2CDPHv2bXMuz4tEPiF7m4PVTRpbSvHG1m2MpstBD7MHILQQdNI1hOb8fXuISY0I_q1iFyE-yOb2aLCw...",
            "price": "$9.95",
            "title": "Sweet Potato Knish"
          }
        ],
        "title": "Sides"
      }
    ],
    "highlights": [
      {
        "currency": "USD",
        "extracted_price": 30.0,
        "images": [
          "https://lh3.googleusercontent.com/grass-cs/AL4_8Wi4-DqYVy9mlE9FmVDAAbx257Xo_lKRUcbBE90Of32v0Gr9mXMxYiCTFulD69V_WQSIn_bgNPC0sOjdCFpSQI0BscZBAmoFt93G5LlNOQ3CPA..."
        ],
        "kgmid": "/g/11q49hjpfn",
        "popular": true,
        "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AL4_8Wi4-DqYVy9mlE9FmVDAAbx257Xo_lKRUcbBE90Of32v0Gr9mXMxYiCTFulD69V_WQSIn_bgNPC0sOjdCFpSQI0BscZBAmoFt93G5LlNOQ3CPA...",
        "title": "Katz's Brisket Sandwich"
      }
    ],
    "images": [
      {
        "image": "https://lh3.googleusercontent.com/grass-cs/AL4_8Wivwp642zZSrQcOvn4PgmFNEpOF6cZdAX0b-9Fx23KSutEWsFEg4Y_SxTZF96jMzTKp2yYfe7B5HG0W5d1jORlAiUD-a-UZx_o_xe0Q2Hhf1m...",
        "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AL4_8Wivwp642zZSrQcOvn4PgmFNEpOF6cZdAX0b-9Fx23KSutEWsFEg4Y_SxTZF96jMzTKp2yYfe7B5HG0W5d1jORlAiUD-a-UZx_o_xe0Q2Hhf1m..."
      }
    ],
    "images_link": "http://local.google.com/place?id=3545819340560108778&use=srp&ibp=gwp;0,7#lkt=LocalPoiPhotos&lpg=ao:1,cid:CgIYIQ%3D%3D",
    "provider": {
      "logo": "https://lh3.googleusercontent.com/8EhyV-XkusQMM94msl4rJ2UvtVjk4z5AMWVhePeYUjqFmVIa6p6Gfm-fLb1rNVGRFFQ",
      "name": "DoorDash"
    }
  },
  "place": {
    "data_id": "0x89c2598f7ff4aa09:0x313547e757cb8cea",
    "name": "Katz's Delicatessen",
    "serpapi_google_maps_reviews_link": "https://serpapi.com/search.json?data_id=0x89c2598f7ff4aa09%3A0x313547e757cb8cea&engine=google_maps_reviews&hl=en"
  },
  "search_metadata": {
    "created_at": "2026-12-28 03:55:09 UTC",
    "google_place_menu_url": "https://www.google.com/async/callback:8076?fc=ErUBCndBRERiV2VZZjNGNUplMFdVWi1xcnpXU0tNUHViVmZnX1RyZ1ptTWFwdDAxTDFTSnFsOExGZGV0Z2VFWXFUNUo0Zm9yN2VGUGE1eldsQ1d...",
    "id": "6b31dd9d0ab18d969d0dae4e",
    "json_endpoint": "https://serpapi.com/searches/mMT6k8sWMp6OpCR7j0NVgOc6QtMZGAE2YlvG7-4NZtA/6b31dd9d0ab18d969d0dae4e.json",
    "markdown_endpoint": "https://serpapi.com/searches/mMT6k8sWMp6OpCR7j0NVgOc6QtMZGAE2YlvG7-4NZtA/6b31dd9d0ab18d969d0dae4e.md",
    "prettify_html_file": "https://serpapi.com/searches/mMT6k8sWMp6OpCR7j0NVgOc6QtMZGAE2YlvG7-4NZtA/6b31dd9d0ab18d969d0dae4e.prettify",
    "processed_at": "2026-12-28 03:55:09 UTC",
    "raw_html_file": "https://serpapi.com/searches/mMT6k8sWMp6OpCR7j0NVgOc6QtMZGAE2YlvG7-4NZtA/6b31dd9d0ab18d969d0dae4e.html",
    "status": "Success",
    "total_time_taken": 0.87
  },
  "search_parameters": {
    "engine": "google_place_menu",
    "gl": "us",
    "hl": "en",
    "place_menu_token": "ErUBCndBRERiV2VZZjNGNUplMFdVWi1xcnpXU0tNUHViVmZnX1RyZ1ptTWFwdDAxTDFTSnFsOExGZGV0Z2VFWXFUNUo0Zm9yN2VGUGE1eldsQ1dVR250cXV0RVdjcEx5MFctbmJjMGIwaE84ZjVVck9wWG9zT..."
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `menu.categories[].title` | Name of the menu category, such as Sides or Beverages. |
| `menu.categories[].items[].title` | Name of the individual food or drink item. |
| `menu.categories[].items[].description` | Text description and ingredients of the menu item. |
| `menu.categories[].items[].extracted_price` | Numeric value of the item price. |
| `menu.highlights[].title` | Name of a featured or frequently ordered dish. |
| `menu.highlights[].popular` | Boolean flag indicating whether the item is designated as popular. |
| `menu.provider.name` | Name of the ordering service providing the menu listings. |
| `place.name` | Name of the venue or establishment. |

### Notes

- The place_menu_token parameter is required and corresponds to the token found in knowledge graph results.
- The gl and hl parameters accept two-letter country and language codes, defaulting to us and en.
- Menus and item lists depend on place availability and will return empty if the venue does not maintain an active menu listing.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/google-maps/place-menu.json`](../../../catalog/models/google-maps/place-menu.json) · Store page: https://www.sandbase.ai/model/google-maps/place-menu
