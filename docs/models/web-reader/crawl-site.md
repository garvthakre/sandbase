# Web Reader Site Crawl Markdown API: pricing, parameters and code examples

`web-reader/crawl-site` · data API · Web Reader · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/web-reader.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=web-reader%2Fcrawl-site#inspect)

**Price:** $0.002937 per run in this example (actual price may vary) · **Modes:** sync

Get Markdown content from multiple linked pages on a single domain starting from a base URL.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.002937 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.002937)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=web-reader%2Fcrawl-site#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=web-reader%2Fcrawl-site#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "web-reader/crawl-site", "url": "https://www.python.org/about/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('web-reader/crawl-site', {'url': 'https://www.python.org/about/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("web-reader/crawl-site", {
  "url": "https://www.python.org/about/"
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
	result, err := c.Run(ctx, "web-reader/crawl-site", sandbase.Params{
		"url": "https://www.python.org/about/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/web-reader/crawl-site` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Address of the first page; only links on the same domain are followed. Only public http and https addresses on port 80 or 443, with no user name or password; private and local addresses are refused before any charge.  |
| `depth` | integer |  | How many links to follow from the first page: 1 (default) or 2.  |
| `max_pages` | integer |  | Most pages to read, the first one included, 1 to 25; 10 when left out.  |
| `path_prefix` | string |  | Follow only links whose path starts with this, such as /docs. The first page is read either way.  |
| `max_chars_per_page` | integer |  | Most characters of content for each page, 100 to 50000; 3000 when left out.  |

## Details

This endpoint extracts structured Markdown text from an initial web page and follows internal links on the same domain. It accepts a starting web address alongside optional settings for crawl depth, character limits, and path restrictions. The response includes an array of page records with extracted text, titles, and HTTP statuses.

### Use cases

- Extract entire documentation sections into Markdown for local search indexing.
- Ingest knowledge bases from company websites into machine learning retrieval pipelines.
- Collect articles from a blog by restricting link traversal to a specific path prefix.
- Audit page titles and HTTP status codes across connected pages of a single domain.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/web-reader/crawl-site" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.python.org/about/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Address of the first page; only links on the same domain are followed. Only public http and https addresses on port 80 or 443, with no user name or password; private and local addresses are refused before any charge. |
| `depth` | integer | No | How many links to follow from the first page: 1 (default) or 2. |
| `max_chars_per_page` | integer | No | Most characters of content for each page, 100 to 50000; 3000 when left out. |
| `max_pages` | integer | No | Most pages to read, the first one included, 1 to 25; 10 when left out. |
| `path_prefix` | string | No | Follow only links whose path starts with this, such as /docs. The first page is read either way. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "crawl_site",
  "count": 10,
  "platform": "web_reader",
  "results": [
    {
      "content": "## Getting Started\n\nPython can be easy to pick up whether you're a first time programmer or you're experienced with other languages. The following pages are ...",
      "content_chars": 2964,
      "depth": 0,
      "description": "The official home of the Python Programming Language",
      "final_url": "https://www.python.org/about/",
      "http_status": 200,
      "is_read": true,
      "is_short": false,
      "is_truncated": false,
      "platform": "web_reader",
      "title": "Welcome to Python.org",
      "url": "https://www.python.org/about/"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of pages read and returned in the response. |
| `results[].url` | The address discovered and requested for the page. |
| `results[].final_url` | The final destination address after following HTTP redirects. |
| `results[].title` | The HTML title element of the page. |
| `results[].content` | The extracted page text formatted as Markdown. |
| `results[].content_chars` | Total character count of the extracted Markdown content. |
| `results[].depth` | Number of link hops from the initial seed page, where 0 is the seed page itself. |
| `results[].http_status` | The HTTP response status code received from the web server. |

### Notes

- The url parameter requires a public HTTP or HTTPS address on port 80 or 443 without embedded credentials.
- max_pages accepts an integer from 1 to 25 and defaults to 10.
- depth supports either 1 or 2 link hops from the initial address.
- path_prefix restricts link following to paths starting with the specified string, though the initial page is always read regardless of the prefix.

### Pricing

$0.002937 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/web-reader/crawl-site.json`](../../../catalog/models/web-reader/crawl-site.json) · Store page: https://www.sandbase.ai/model/web-reader/crawl-site
