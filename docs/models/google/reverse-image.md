# Google Reverse Image Search Results API: pricing, parameters and code examples

`google/reverse-image` · data API · Google · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/google.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=google%2Freverse-image#inspect)

**Price:** $0.01 per call · **Modes:** sync

Search Google using an image link to retrieve matching web pages and related visual search results. Accepts an image URL alongside optional geographic and language filters.

## Pricing

- **$0.01 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=google%2Freverse-image#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=google%2Freverse-image#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "google/reverse-image", "image_url": "https://www.sftravel.com/sites/default/files/styles/hero/public/2024-06/golden-gate-bridge-bay-sunset.jpg"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('google/reverse-image', {'image_url': 'https://www.sftravel.com/sites/default/files/styles/hero/public/2024-06/golden-gate-bridge-bay-sunset.jpg'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("google/reverse-image", {
  "image_url": "https://www.sftravel.com/sites/default/files/styles/hero/public/2024-06/golden-gate-bridge-bay-sunset.jpg"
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
	result, err := c.Run(ctx, "google/reverse-image", sandbase.Params{
		"image_url": "https://www.sftravel.com/sites/default/files/styles/hero/public/2024-06/golden-gate-bridge-bay-sunset.jpg",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/google/reverse-image` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Parameter defines the query you want to search. You can also include location in a query as location parameter doesn't work for this kind of search.  |
| `gl` | string |  | Parameter defines the country to use for the Google search. It's a two-letter country code. (e.g., us for the United States, uk for United Kingdom, or fr for France) Head to the [Google countries…  |
| `hl` | string |  | Parameter defines the language to use for the Google Reverse Image search. It's a two or three-letter language code. (e.g., en for English, es for Spanish, or fr for French), optionally followed by a two-letter or…  |
| `lr` | string |  | Parameter defines one or multiple languages to limit the search to. It uses lang_{two-letter language code} to specify languages and \ \| as a delimiter. (e.g., lang_fr\ \| lang_de will only search French and German…  |
| `tbs` | string |  | (to be searched) parameter defines advanced search parameters that aren't possible in the regular query field. (e.g., advanced search for dates, size, etc.).  |
| `safe` | string |  | Parameter defines the level of filtering for adult content. It can be set to active or off, by default Google will blur explicit content.  |
| `uule` | string |  | Parameter is the Google encoded location you want to use for the search. **uule and location parameters can't be used together.** **For consistent results with coordinates-based uule parameter, a matching gl parameter…  |
| `start` | string |  | Parameter defines the result offset. It skips the given number of results. It's used for pagination. (e.g., 0 (default) is the first page of results, 10 is the 2nd page of results, 20 is the 3rd page of results, etc.).  |
| `location` | string |  | Parameter defines from where you want the search to originate. If several locations match the location requested, we'll pick the most popular one. Head to the [/locations.json API](https://serpapi.com/locations-api) if…  |
| `image_url` | string | yes | Parameter defines URL for an image to perform reverse search.  |
| `google_domain` | string |  | Parameter defines the Google domain to use. It defaults to google.com. Head to the [Google domains page](https://serpapi.com/google-domains) for a full list of supported Google domains.  |

## Details

This API retrieves search results and matching web pages indexed by Google for a given image URL. It allows you to inspect visual matches, related web links, and search metadata. You must supply an image URL, with optional parameters to tune the country, language, and search domain.

### Use cases

- Locate external web pages that display a specific image.
- Verify original image sources and find higher-resolution copies across the web.
- Monitor unauthorized appearances of digital visual assets on third-party websites.
- Inspect regional variations in visual search matches by adjusting country and language parameters.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/google/reverse-image" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"image_url": "https://www.sftravel.com/sites/default/files/styles/hero/public/2024-06/golden-gate-bridge-bay-sunset.jpg"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `q` | string | No | Parameter defines the query you want to search. You can also include location in a query as location parameter doesn't work for this kind of search. |
| `location` | string | No | Parameter defines from where you want the search to originate. If several locations match the location requested, we'll pick the most popular one. Head to the [/locations.json API](https://serpapi.com/locations-api) if you need more precise control. The location and uule parameters can't be used together. It is recommended to specify location at the city level in order to simulate a real user’s search. If location is omitted, the search may take on the location of the proxy. |
| `uule` | string | No | Parameter is the Google encoded location you want to use for the search. **uule and location parameters can't be used together.** **For consistent results with coordinates-based uule parameter, a matching gl parameter is required.** **Head to [UULE Generator](https://serpapi.com/tools/uule-generator) if you need to convert a location or GPS coordinates to uule parameter, and vice versa.** |
| `google_domain` | string | No | Parameter defines the Google domain to use. It defaults to google.com. Head to the [Google domains page](https://serpapi.com/google-domains) for a full list of supported Google domains. |
| `gl` | string | No | Parameter defines the country to use for the Google search. It's a two-letter country code. (e.g., us for the United States, uk for United Kingdom, or fr for France) Head to the [Google countries page](https://serpapi.com/google-countries) for a full list of supported Google countries. |
| `hl` | string | No | Parameter defines the language to use for the Google Reverse Image search. It's a two or three-letter language code. (e.g., en for English, es for Spanish, or fr for French), optionally followed by a two-letter or three-digit region code (e.g., en-gb for British English, or es-419 for Latin American Spanish). Head to the [Google languages page](https://serpapi.com/google-languages) for a full list of supported Google languages. |
| `lr` | string | No | Parameter defines one or multiple languages to limit the search to. It uses lang_{two-letter language code} to specify languages and \ / as a delimiter. (e.g., lang_fr\ / lang_de will only search French and German pages). |
| `start` | string | No | Parameter defines the result offset. It skips the given number of results. It's used for pagination. (e.g., 0 (default) is the first page of results, 10 is the 2nd page of results, 20 is the 3rd page of results, etc.). |
| `image_url` | string | Yes | Parameter defines URL for an image to perform reverse search. |
| `safe` | string | No | Parameter defines the level of filtering for adult content. It can be set to active or off, by default Google will blur explicit content. |
| `tbs` | string | No | (to be searched) parameter defines advanced search parameters that aren't possible in the regular query field. (e.g., advanced search for dates, size, etc.). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "error": "Google Reverse Image hasn't returned any results for this query.",
  "search_information": {
    "organic_results_state": "Fully empty",
    "time_taken_displayed": 0.08,
    "total_results": 0
  },
  "search_metadata": {
    "created_at": "2026-12-28 03:50:33 UTC",
    "google_reverse_image_url": "https://www.google.com/searchbyimage?image_url=https://www.sftravel.com/sites/default/files/styles/hero/public/2024-06/golden-gate-bridge-bay-sunset.jpg&sbis...",
    "id": "6b31dc89d5fd74fe7769776f",
    "json_endpoint": "https://serpapi.com/searches/aGYmYsshVplKHZgJhyur_sMPPBStIKoN6EW0FWyqLkc/6b31dc89d5fd74fe7769776f.json",
    "markdown_endpoint": "https://serpapi.com/searches/aGYmYsshVplKHZgJhyur_sMPPBStIKoN6EW0FWyqLkc/6b31dc89d5fd74fe7769776f.md",
    "processed_at": "2026-12-28 03:50:33 UTC",
    "raw_html_file": "https://serpapi.com/searches/aGYmYsshVplKHZgJhyur_sMPPBStIKoN6EW0FWyqLkc/6b31dc89d5fd74fe7769776f.html",
    "status": "Success",
    "total_time_taken": 9.1
  },
  "search_parameters": {
    "device": "desktop",
    "engine": "google_reverse_image",
    "google_domain": "google.com",
    "image_url": "https://www.sftravel.com/sites/default/files/styles/hero/public/2024-06/golden-gate-bridge-bay-sunset.jpg"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `error` | An explanation message returned when Google finds no results for the specified query or image. |
| `search_information.organic_results_state` | The state of the organic search results, indicating whether results were found or empty. |
| `search_information.total_results` | The total number of results found by Google for the search. |
| `search_metadata.google_reverse_image_url` | The direct Google search URL constructed for the reverse image query. |
| `search_metadata.id` | The unique identifier assigned to the search execution. |
| `search_metadata.status` | The processing status of the search request. |
| `search_parameters.engine` | The search engine type used to process the query. |
| `search_parameters.image_url` | The image link submitted for the reverse search. |

### Notes

- Input images must be provided via a publicly accessible link using the image_url parameter.
- Pagination is controlled using the start parameter, which offsets results in multiples of 10.
- The location and uule parameters are mutually exclusive and cannot be used together in the same request.
- When Google finds no matches for an image, an error message is returned and total_results displays as 0.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/google/reverse-image.json`](../../../catalog/models/google/reverse-image.json) · Store page: https://www.sandbase.ai/model/google/reverse-image
