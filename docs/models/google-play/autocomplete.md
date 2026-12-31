# Google Play Autocomplete Suggestions API: pricing, parameters and code examples

`google-play/autocomplete` · data API · Google Play · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/google-play.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=google-play%2Fautocomplete#inspect)

**Price:** $0.01 per call · **Modes:** sync

Get autocomplete query suggestions from the Google Play Store search box based on a partial or full search term.

## Pricing

- **$0.01 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=google-play%2Fautocomplete#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=google-play%2Fautocomplete#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "google-play/autocomplete", "q": "spotify"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('google-play/autocomplete', {'q': 'spotify'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("google-play/autocomplete", {
  "q": "spotify"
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
	result, err := c.Run(ctx, "google-play/autocomplete", sandbase.Params{
		"q": "spotify",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/google-play/autocomplete` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Parameter defines the search query. A query that would be used to provide completion options on the Google Play Store.  |
| `gl` | string |  | Parameter defines the country to use for the Google Play Autocomplete search. It's a two-letter country code. (e.g., us (default) for the United States, uk for United Kingdom, or fr for France). You can find the full…  |
| `hl` | string |  | Parameter defines the language to use for the Google Play Autocomplete search. It's a two or three-letter language code. (e.g., en (default) for English, es for Spanish, or fr for French), optionally followed by a…  |
| `store` | string |  | Parameter defines the Google Play Store tab to get the suggestions from. It defaults to apps. Available options: games - Games apps - Apps (default) movies - Movies & TV books - Books kids - Kids shop - Shop devices…  |

## Details

This endpoint returns autocomplete suggestions displayed in the Google Play Store search bar for apps, games, movies, and books. It requires a text query and accepts optional parameters to filter by country, language, and store category. Each entry provides the suggested keyword phrase, its display rank, and direct result links.

### Use cases

- Analyze trending keyword completions for App Store Optimization (ASO) strategies.
- Populate search suggestion dropdowns in custom app discovery tools.
- Track keyword variation popularity across different regional Google Play Store storefronts.
- Discover related terms and consumer phrasing for mobile software and media.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/google-play/autocomplete" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "spotify"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `q` | string | Yes | Parameter defines the search query. A query that would be used to provide completion options on the Google Play Store. |
| `gl` | string | No | Parameter defines the country to use for the Google Play Autocomplete search. It's a two-letter country code. (e.g., us (default) for the United States, uk for United Kingdom, or fr for France). You can find the full list of Google Play country availability here: [Google Play Countries](https://support.google.com/googleplay/answer/143779). Afterwards, head to the [Google countries page](https://serpapi.com/google-countries) for a two-letter country code. |
| `hl` | string | No | Parameter defines the language to use for the Google Play Autocomplete search. It's a two or three-letter language code. (e.g., en (default) for English, es for Spanish, or fr for French), optionally followed by a two-letter or three-digit region code (e.g., en-gb for British English, or es-419 for Latin American Spanish). Head to the [Google languages page](https://serpapi.com/google-languages) for a full list of supported Google languages. |
| `store` | string | No | Parameter defines the Google Play Store tab to get the suggestions from. It defaults to apps. Available options: games - Games apps - Apps (default) movies - Movies & TV books - Books kids - Kids shop - Shop devices **The games, apps, kids and shop tabs share one search box, so they return the same suggestions.** |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "search_metadata": {
    "created_at": "2026-12-27 18:33:38 UTC",
    "google_play_autocomplete_url": "https://play.google.com/store/apps?hl=en&gl=us",
    "id": "6b315a02934695743064fdd4",
    "json_endpoint": "https://serpapi.com/searches/hGi14HDdltC2FQf3SroFoX3rNejcLSH2Pt8cESEhQHI/6b315a02934695743064fdd4.json",
    "markdown_endpoint": "https://serpapi.com/searches/hGi14HDdltC2FQf3SroFoX3rNejcLSH2Pt8cESEhQHI/6b315a02934695743064fdd4.md",
    "prettify_html_file": "https://serpapi.com/searches/hGi14HDdltC2FQf3SroFoX3rNejcLSH2Pt8cESEhQHI/6b315a02934695743064fdd4.prettify",
    "processed_at": "2026-12-27 18:33:38 UTC",
    "raw_html_file": "https://serpapi.com/searches/hGi14HDdltC2FQf3SroFoX3rNejcLSH2Pt8cESEhQHI/6b315a02934695743064fdd4.html",
    "status": "Success",
    "total_time_taken": 0.29
  },
  "search_parameters": {
    "engine": "google_play_autocomplete",
    "gl": "us",
    "hl": "en",
    "q": "spotify",
    "store": "apps"
  },
  "suggestions": [
    {
      "link": "https://play.google.com/store/search?q=spotify&c=apps",
      "position": 1,
      "serpapi_google_play_link": "https://serpapi.com/search.json?engine=google_play&gl=us&hl=en&q=spotify&store=apps",
      "value": "spotify"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `search_metadata.status` | The execution status of the request. |
| `search_parameters.q` | The query term used to retrieve autocomplete options. |
| `search_parameters.store` | The store department or tab targeted for the search suggestions. |
| `suggestions[]` | List of recommended query completions returned by the store. |
| `suggestions[].position` | The order in which the recommendation appears in the search dropdown. |
| `suggestions[].value` | The suggested search phrase text. |
| `suggestions[].link` | The direct URL to the Google Play Store search results page for the suggested phrase. |

### Notes

- The store parameter defaults to apps, with additional options for games, movies, books, kids, and shop.
- The games, apps, kids, and shop categories share a unified search index and return the same suggestions.
- Localization parameters gl (country) and hl (language) accept standard two-letter and regional language codes.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/google-play/autocomplete.json`](../../../catalog/models/google-play/autocomplete.json) · Store page: https://www.sandbase.ai/model/google-play/autocomplete
