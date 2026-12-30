# Fandom Wikis Site Info API: pricing, parameters and code examples

`fandom/site-info` · data API · Fandom Wikis · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fandom-wikis.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fandom%2Fsite-info#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Confirm a Fandom wiki subdomain exists and inspect its size and metadata.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fandom%2Fsite-info#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fandom%2Fsite-info#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fandom/site-info", "wiki": "starwars"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fandom/site-info', {'wiki': 'starwars'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fandom/site-info", {
  "wiki": "starwars"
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
	result, err := c.Run(ctx, "fandom/site-info", sandbase.Params{
		"wiki": "starwars",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fandom/site-info` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `wiki` | string | yes | Fandom wiki subdomain (e.g. starwars, minecraft) or full https://<wiki>.fandom.com URL.  |

## Details

The Fandom Wikis Site Info API returns metadata, MediaWiki configuration details, and activity metrics for a specific Fandom community. It requires a single parameter specifying the wiki by subdomain or full URL. The response includes core properties such as language, site name, software version, and page counts.

### Use cases

- Confirm that a specific Fandom wiki subdomain exists and resolve its official site name.
- Evaluate community scale and activity by inspecting page counts, article numbers, and active editors.
- Determine the default language and root URL before scraping or querying content pages.
- Track historical growth in edits and media uploads across targeted wiki communities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fandom/site-info" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"wiki": "starwars"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `wiki` | string | Yes | Fandom wiki subdomain (e.g. starwars, minecraft) or full https://<wiki>.fandom.com URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "base_url": "https://starwars.fandom.com/wiki/Main_Page",
  "generator": "MediaWiki 1.43.14",
  "language": "en",
  "main_page": "Main Page",
  "server": "https://starwars.fandom.com",
  "sitename": "Wookieepedia",
  "source_url": "https://starwars.fandom.com/api.php?action=query&meta=siteinfo&siprop=general%7Cstatistics&format=json&formatversion=2",
  "statistics": {
    "active_users": 455,
    "admins": 17,
    "articles": 238446,
    "edits": 15882515,
    "images": 161896,
    "pages": 747041,
    "users": 45850079
  },
  "wiki": "starwars",
  "wiki_id": "starwars"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `sitename` | The human-readable display name of the wiki community. |
| `language` | The primary language code configured for the wiki, such as 'en'. |
| `generator` | The MediaWiki software version running the wiki instance. |
| `server` | The root base domain URL hosting the wiki. |
| `statistics.articles` | The total number of content articles published on the wiki, as an integer. |
| `statistics.pages` | The total count of all pages across all namespaces, including talk, user, and administrative pages. |
| `statistics.edits` | The cumulative number of edits made across all pages since the wiki's creation. |
| `statistics.active_users` | The count of registered users who performed an action within the recent tracking window. |
| `statistics.images` | The total number of uploaded media and image files hosted on the wiki. |

### Notes

- The 'wiki' parameter accepts either the standalone subdomain string (e.g., 'starwars') or the complete URL (e.g., 'https://starwars.fandom.com').
- This endpoint returns single-object metadata for the whole wiki and does not use pagination.
- To retrieve individual article content or browse wiki entries, use [fandom/get-page](get-page.md) or [fandom/search-pages](search-pages.md).
- Data comes from Fandom Wikis and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fandom/site-info.json`](../../../catalog/models/fandom/site-info.json) · Store page: https://www.sandbase.ai/model/fandom/site-info
