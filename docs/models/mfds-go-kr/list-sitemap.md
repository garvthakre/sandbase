# Ministry of Food and Drug Safety Sitemap Entries API: pricing, parameters and code examples

`mfds-go-kr/list-sitemap` · data API · Ministry of Food and Drug Safety · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ministry-of-food-and-drug-safety.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mfds-go-kr%2Flist-sitemap#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering indexed URLs, last-modified dates, and priorities published in MFDS's XML sitemap.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mfds-go-kr%2Flist-sitemap#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mfds-go-kr%2Flist-sitemap#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mfds-go-kr/list-sitemap"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mfds-go-kr/list-sitemap', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mfds-go-kr/list-sitemap", {});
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
	result, err := c.Run(ctx, "mfds-go-kr/list-sitemap", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mfds-go-kr/list-sitemap` with the body above minus `model`.

## Details

This API fetches and parses the official XML sitemap published by the South Korean Ministry of Food and Drug Safety (MFDS). It returns a list of indexed site URLs alongside their update frequencies, modification dates, and search priorities. The endpoint takes no input parameters.

### Use cases

- Discovering primary web pages and portal sections across the official MFDS website.
- Seeding web scrapers and crawlers with prioritized entry URLs for Korean regulatory information.
- Auditing publication and modification dates to detect stale or updated portal resources.
- Monitoring changes to the top-level site structure of the MFDS domain over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mfds-go-kr/list-sitemap" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "changefreq": "monthly",
      "lastmod": "2021-01-21",
      "priority": "0.1",
      "url": "https://www.mfds.go.kr"
    }
  ],
  "source_url": "https://www.mfds.go.kr/sitemap.xml",
  "total_count": 5
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of parsed URL entries found in the sitemap. |
| `items[].url` | The fully qualified HTTP or HTTPS URL of the indexed page. |
| `items[].lastmod` | The date the page was last updated, formatted as YYYY-MM-DD. |
| `items[].changefreq` | The anticipated update frequency declared in the sitemap, such as 'monthly'. |
| `items[].priority` | The relative crawling priority of the URL as declared in the sitemap, formatted as a decimal string. |
| `source_url` | The raw XML sitemap URL from which the data was parsed. |
| `total_count` | Total number of URL entries contained in the response. |

### Notes

- This endpoint requires no query parameters or request body payload.
- Entries reflect only the URLs defined in the root sitemap file and do not represent a full catalog of all board posts.
- To inspect specific bulletin board listings discovered through sitemap URLs, use [mfds-go-kr/list-board](list-board.md) and [mfds-go-kr/get-post](get-post.md).
- Data comes from Ministry of Food and Drug Safety and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mfds-go-kr/list-sitemap.json`](../../../catalog/models/mfds-go-kr/list-sitemap.json) · Store page: https://www.sandbase.ai/model/mfds-go-kr/list-sitemap
