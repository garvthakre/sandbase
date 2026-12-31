# Remotion Developer Docs Page Directory API: pricing, parameters and code examples

`remotion/list-docs` · data API · Remotion Developer Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/remotion-developer-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=remotion%2Flist-docs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering Remotion documentation URLs, API pages, or blog posts by section or keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=remotion%2Flist-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=remotion%2Flist-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "remotion/list-docs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('remotion/list-docs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("remotion/list-docs", {});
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
	result, err := c.Run(ctx, "remotion/list-docs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/remotion/list-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum pages to return (default 25, max 200).  |
| `query` | string |  | Optional case-insensitive substring filter on URL path or slug.  |
| `section` | string |  | Optional top-level section filter (default all).  |

## Details

This API retrieves and filters URLs from the Remotion documentation sitemap. It returns page paths, section categories, and full URLs based on optional filtering parameters. Requests accept an optional keyword query, section name filter, and a limit on the number of returned results.

### Use cases

- Finding specific Remotion API reference pages by matching keywords against URL paths.
- Listing all published pages under a single top-level section such as docs or blog.
- Building an index of documentation URLs prior to extracting page content.
- Discovering newly added elements, effects, or templates available in the documentation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/remotion/list-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum pages to return (default 25, max 200). |
| `query` | string | No | Optional case-insensitive substring filter on URL path or slug. |
| `section` | string | No | Optional top-level section filter (default all). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "path": "/about",
      "section": "about",
      "slug": "about",
      "url": "https://www.remotion.dev/about/"
    }
  ],
  "returned": 25,
  "total": 1666,
  "url": "https://www.remotion.dev/docs-sitemap.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of documentation page records matching the query parameters. |
| `items[].path` | The relative path of the page on the Remotion website. |
| `items[].section` | The top-level category or section name derived from the URL path. |
| `items[].slug` | The trailing identifier or page slug in the URL. |
| `items[].url` | The full canonical URL of the documentation page. |
| `returned` | The number of items included in the current response. |
| `total` | The total count of pages that matched the filter criteria. |
| `url` | The source sitemap URL used to generate the listings. |

### Notes

- The limit parameter controls result count, defaulting to 25 and capped at 200.
- The query parameter performs a case-insensitive substring match across both URL paths and slugs.
- Retrieved paths and URLs can be passed directly to [remotion/get-doc](get-doc.md) to fetch the full markdown or HTML content of a specific page.
- Data comes from Remotion Developer Docs and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/remotion/list-docs.json`](../../../catalog/models/remotion/list-docs.json) · Store page: https://www.sandbase.ai/model/remotion/list-docs
