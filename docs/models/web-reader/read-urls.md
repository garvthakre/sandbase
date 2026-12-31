# Web Reader Batch URL Markdown API: pricing, parameters and code examples

`web-reader/read-urls` · data API · Web Reader · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/web-reader.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=web-reader%2Fread-urls#inspect)

**Price:** $0.001791 per run in this example (actual price may vary) · **Modes:** sync

Get parsed Markdown content and metadata for up to 20 public web addresses in a single call.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.001791 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.001791)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=web-reader%2Fread-urls#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=web-reader%2Fread-urls#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "web-reader/read-urls", "page_urls": ["https://www.python.org/about/", "https://github.com/python/cpython"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('web-reader/read-urls', {'page_urls': ['https://www.python.org/about/', 'https://github.com/python/cpython']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("web-reader/read-urls", {
  "page_urls": [
    "https://www.python.org/about/",
    "https://github.com/python/cpython"
  ]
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
	result, err := c.Run(ctx, "web-reader/read-urls", sandbase.Params{
		"page_urls": []any{"https://www.python.org/about/", "https://github.com/python/cpython"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/web-reader/read-urls` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `max_chars` | integer |  | Most characters of content for the whole batch, 100 to 200000; 30000 when left out. Short pages are kept whole as far as possible and long pages share the rest.  |
| `page_urls` | array | yes | Addresses of the pages to read, as an array of 1 to 20; a repeated one is read once. Only public http and https addresses on port 80 or 443, with no user name or password; private and local addresses are refused before…  |

## Details

This endpoint extracts page text, titles, descriptions, and HTTP status codes from multiple web addresses. It requires an array of 1 to 20 public URLs and accepts an optional character budget across the requested batch.

### Use cases

- Extract clean text from multiple articles or blog posts for language model ingestion.
- Inspect page titles, meta descriptions, and HTTP status codes across a batch of external links.
- Convert online technical documentation into structured Markdown for offline indexing.
- Retrieve website content and descriptions across multiple project repositories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/web-reader/read-urls" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"page_urls": ["https://www.python.org/about/", "https://github.com/python/cpython"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page_urls` | array<string> | Yes | Addresses of the pages to read, as an array of 1 to 20; a repeated one is read once. Only public http and https addresses on port 80 or 443, with no user name or password; private and local addresses are refused before any charge. One that does not qualify stops the whole call. |
| `max_chars` | integer | No | Most characters of content for the whole batch, 100 to 200000; 30000 when left out. Short pages are kept whole as far as possible and long pages share the rest. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "read_urls",
  "count": 2,
  "platform": "web_reader",
  "results": [
    {
      "content": "## Getting Started\n\nPython can be easy to pick up whether you're a first time programmer or you're experienced with other languages. The following pages are ...",
      "content_chars": 2964,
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
| `count` | The total number of web pages processed in the response. |
| `results[].content` | The extracted text of the webpage formatted as Markdown. |
| `results[].content_chars` | The character count of the returned Markdown content. |
| `results[].description` | The meta description text found on the webpage. |
| `results[].final_url` | The resolved web address after following any server redirects. |
| `results[].http_status` | The HTTP status code returned by the target web server. |
| `results[].is_read` | A flag indicating whether the webpage was successfully fetched and parsed. |
| `results[].is_truncated` | A flag indicating whether content was shortened to respect the character budget. |
| `results[].title` | The title of the webpage. |

### Notes

- Requests accept between 1 and 20 public HTTP or HTTPS web addresses on ports 80 or 443.
- The max_chars parameter defines the aggregate character limit across all pages, accepting values from 100 to 200,000 with a default of 30,000.
- Duplicate URLs within the input list are processed only once.
- Private, local, or credential-protected addresses stop execution for the entire request.

### Pricing

$0.001791 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/web-reader/read-urls.json`](../../../catalog/models/web-reader/read-urls.json) · Store page: https://www.sandbase.ai/model/web-reader/read-urls
