# National Laboratory of the Rockies Search Site API: pricing, parameters and code examples

`nlr/search-site` · data API · National Laboratory of the Rockies · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-laboratory-of-the-rockies.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nlr%2Fsearch-site#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Searching National Laboratory of the Rockies (NLR / NREL) research, solar/wind/geothermal reports, and energy data pages.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nlr%2Fsearch-site#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nlr%2Fsearch-site#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nlr/search-site", "query": "solar"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nlr/search-site', {'query': 'solar'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nlr/search-site", {
  "query": "solar"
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
	result, err := c.Run(ctx, "nlr/search-site", sandbase.Params{
		"query": "solar",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nlr/search-site` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum results to return from this page (default 10, max 50).  |
| `query` | string | yes | Search keywords (e.g. solar, geothermal, wind, hydrogen).  |
| `offset` | number |  | Zero-based result offset (default 0).  |
| `continuation` | string |  | Opaque offset cursor from a previous page.  |

## Details

This API queries research pages, technical tools, and reports across nlr.gov using search keywords. It accepts keyword queries along with optional pagination limits and offset values, returning ranked web and document matches.

### Use cases

- Locate computational modeling tools and datasets such as the System Advisor Model (SAM).
- Find field monitoring data and project documentation for solar radiation and wind energy installations.
- Retrieve technical reports on grid modernization initiatives and international renewable energy collaborations.
- Index direct links and summaries for renewable energy resources across NLR domains.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nlr/search-site" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "solar"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque offset cursor from a previous page. |
| `limit` | number | No | Maximum results to return from this page (default 10, max 50). |
| `offset` | number | No | Zero-based result offset (default 0). |
| `query` | string | Yes | Search keywords (e.g. solar, geothermal, wind, hydrogen). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "10",
  "items": [
    {
      "description": "Battery Videos Battery Publications Battery Cost Data Wind Concentrating Solar CSP Videos CSP Publications CSP Cost Data CSP Validation Marine Energy Hybrid ...",
      "published_at": "Sat, 26 Dec 2026 23:49:44 MST",
      "title": "Welcome - System Advisor Model - SAM",
      "url": "https://sam.nlr.gov"
    }
  ],
  "offset": 0,
  "source_url": "https://search4.nlr.gov/texis/search/main.rss?pr=metanlr&query=solar",
  "total": 1136
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | Opaque string token used to fetch the subsequent page of search results. |
| `items` | Array of search result objects matching the query. |
| `items[].title` | The title of the indexed web page or document. |
| `items[].description` | Text snippet or excerpt from the matched resource showing query context. |
| `items[].url` | Direct URL to the indexed resource or web page. |
| `items[].published_at` | Publication or last-indexed date and time string with timezone designation. |
| `offset` | Zero-based index of the first result returned on the current page. |
| `source_url` | Underlying OpenSearch RSS feed URL used to generate the results. |
| `total` | Total number of resources matching the search query across the index. |

### Notes

- Results support pagination using either numeric `offset` values or the opaque `continuation` token, with `limit` capped at 50 (defaults to 10).
- The search query accepts plain text strings such as energy topics, project names, or specific tools.
- For dedicated access to research literature without web pages, see [nlr/list-publications](list-publications.md).
- Data comes from National Laboratory of the Rockies and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nlr/search-site.json`](../../../catalog/models/nlr/search-site.json) · Store page: https://www.sandbase.ai/model/nlr/search-site
