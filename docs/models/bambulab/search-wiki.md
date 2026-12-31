# Bambu Lab Wiki Search API: pricing, parameters and code examples

`bambulab/search-wiki` · data API · Bambu Lab · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bambu-lab.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bambulab%2Fsearch-wiki#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Finding the official guide for a task, part, error code or printer.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bambulab%2Fsearch-wiki#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bambulab%2Fsearch-wiki#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bambulab/search-wiki", "query": "lubricate"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bambulab/search-wiki', {'query': 'lubricate'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bambulab/search-wiki", {
  "query": "lubricate"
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
	result, err := c.Run(ctx, "bambulab/search-wiki", sandbase.Params{
		"query": "lubricate",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bambulab/search-wiki` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based, 50 results a page. Default 1.  |
| `query` | string | yes | Words to look for, e.g. lubricate P2S. An HMS code works too: 0300-0100-0001-0001.  |

## Details

This API searches the official Bambu Lab English wiki for setup, maintenance, part replacement, and error code documentation. It requires a text query and accepts an optional page number for pagination. It returns a paginated list of matching wiki articles with titles, summaries, paths, and URLs.

### Use cases

- Locating troubleshooting and repair documentation by HMS error code.
- Finding specific maintenance instructions, such as axis lubrication or belt tensioning for a printer model.
- Retrieving official AMS and extruder part replacement guides.
- Powering automated support bots that link users directly to official setup and calibration manuals.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bambulab/search-wiki" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "lubricate"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based, 50 results a page. Default 1. |
| `query` | string | Yes | Words to look for, e.g. lubricate P2S. An HMS code works too: 0300-0100-0001-0001. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "next_page": 2,
  "observed_at_ms": 1798474171580,
  "page": 1,
  "query": "lubricate",
  "results": [
    {
      "description": "Guide showing how to lubricate the A1 series Y axis rail",
      "language": "en",
      "path": "a1-mini/maintenance/lubricate-y-axis-with-wd-40-multi-use-product",
      "title": "How to lubricate the A1 series with WD-40 Multi-Use Product",
      "url": "https://wiki.bambulab.com/en/a1-mini/maintenance/lubricate-y-axis-with-wd-40-multi-use-product"
    }
  ],
  "total_count": 62
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | The current 1-based page number of the search results. |
| `count` | The number of search results returned in the current response. |
| `total_count` | The total number of wiki pages matching the search query across all pages. |
| `next_page` | The page number for the subsequent batch of results, or null if on the final page. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the search was processed. |
| `results[].title` | The headline title of the wiki page. |
| `results[].description` | A brief summary of the article's contents, or null if no summary exists. |
| `results[].path` | The relative wiki path for the article, excluding language and domain prefixes. |
| `results[].url` | The full HTTPS URL pointing to the wiki article. |

### Notes

- Search queries match any of the provided words or exact HMS error codes (such as `0300-0100-0001-0001`).
- Results are restricted to English wiki documentation and return up to 50 items per page.
- You can pass the `path` from any result into [bambulab/wiki-page](wiki-page.md) to retrieve the full article body.
- Data comes from Bambu Lab and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bambulab/search-wiki.json`](../../../catalog/models/bambulab/search-wiki.json) · Store page: https://www.sandbase.ai/model/bambulab/search-wiki
