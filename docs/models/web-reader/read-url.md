# Web Reader URL Markdown API: pricing, parameters and code examples

`web-reader/read-url` · data API · Web Reader · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/web-reader.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=web-reader%2Fread-url#inspect)

**Price:** $0.001 per run in this example (actual price may vary) · **Modes:** sync

Get clean Markdown text and metadata from a public web page by providing its URL.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.001 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=web-reader%2Fread-url#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=web-reader%2Fread-url#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "web-reader/read-url", "url": "https://www.python.org/about/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('web-reader/read-url', {'url': 'https://www.python.org/about/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("web-reader/read-url", {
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
	result, err := c.Run(ctx, "web-reader/read-url", sandbase.Params{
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

Same call via the path form: `POST /v1/api/web-reader/read-url` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Address of the page to read. Only public http and https addresses on port 80 or 443, with no user name or password; private and local addresses are refused before any charge.  |
| `max_chars` | integer |  | Most characters of content to return, 100 to 200000; 30000 when left out. Longer content is cut and is_truncated is true.  |

## Details

This endpoint extracts the primary text of a public web page formatted as Markdown, excluding headers, menus, sidebars, and footers. It requires a target URL and accepts an optional character limit. It returns the cleaned text along with the page title, description, HTTP status, and final destination address.

### Use cases

- Convert web articles and blog posts into Markdown for document archives.
- Feed stripped page body text into language models for summarization.
- Verify the final destination address and title of redirected links.
- Collect page descriptions and main text from public reference sites.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/web-reader/read-url" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.python.org/about/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Address of the page to read. Only public http and https addresses on port 80 or 443, with no user name or password; private and local addresses are refused before any charge. |
| `max_chars` | integer | No | Most characters of content to return, 100 to 200000; 30000 when left out. Longer content is cut and is_truncated is true. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "read_url",
  "platform": "web_reader",
  "results": {
    "content": "## Getting Started\n\nPython can be easy to pick up whether you're a first time programmer or you're experienced with other languages. The following pages are ...",
    "content_chars": 2964,
    "description": "The official home of the Python Programming Language",
    "final_url": "https://www.python.org/about/",
    "http_status": 200,
    "is_short": false,
    "is_truncated": false,
    "platform": "web_reader",
    "title": "Welcome to Python.org",
    "url": "https://www.python.org/about/"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results.title` | The title of the web page extracted from the HTML. |
| `results.description` | The meta description or summary tag extracted from the page. |
| `results.final_url` | The destination address after following all HTTP redirects. |
| `results.content` | The main text of the page converted into Markdown format. |
| `results.content_chars` | The number of characters present in the returned content. |
| `results.http_status` | The HTTP response status code received from the destination server. |
| `results.is_truncated` | Indicates whether the content was cut off because it exceeded the character limit. |
| `results.url` | The initial web address supplied in the request. |

### Notes

- Only public HTTP and HTTPS addresses on port 80 or 443 are accepted; private and local addresses are rejected.
- The max_chars parameter accepts values from 100 to 200,000 and defaults to 30,000 when omitted.
- Pages disallowed by robots.txt, PDF documents, and pages requiring user authentication or dynamic browser execution are not supported.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/web-reader/read-url.json`](../../../catalog/models/web-reader/read-url.json) · Store page: https://www.sandbase.ai/model/web-reader/read-url
