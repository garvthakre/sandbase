# MDN Web Docs Document Content API: pricing, parameters and code examples

`developer-mozilla/get-document` · data API · MDN Web Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mdn-web-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=developer-mozilla%2Fget-document#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read the official documentation for a slug or URL from search (or a known MDN URL) for a deep dive; follow `browser_compat_keys` into get_browser_compat.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=developer-mozilla%2Fget-document#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=developer-mozilla%2Fget-document#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "developer-mozilla/get-document", "slug": "Web/API/WebSocket/send"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('developer-mozilla/get-document', {'slug': 'Web/API/WebSocket/send'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("developer-mozilla/get-document", {
  "slug": "Web/API/WebSocket/send"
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
	result, err := c.Run(ctx, "developer-mozilla/get-document", sandbase.Params{
		"slug": "Web/API/WebSocket/send",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/developer-mozilla/get-document` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A full MDN page URL or site-relative `mdn_url` (`/en-US/docs/...`); its locale wins over `locale`.  |
| `slug` | string |  | Page path after `/docs/`, e.g. `Web/API/WebSockets_API` or `Web/HTTP/Guides/Proxy_servers_and_tunneling`. Give either `slug` or `url`.  |
| `locale` | string |  | MDN content locale (the first path segment of a document URL). Defaults to en-US.  |
| `max_chars` | number |  | Cap on the total characters of section content returned. Sections past the cap are dropped and `truncated` is true.  |
| `content_format` | string |  | How prose sections are returned: `markdown` (converted from the site's HTML, links made absolute), `text` (plain text) or `html` (the site's HTML as served).  |

## Details

This API retrieves a complete MDN Web Docs documentation page, including its metadata, table of contents, breadcrumbs, and structured body sections. It requires either a page `slug` or a full MDN `url`, with optional parameters for content format, locale, and response character limits.

### Use cases

- Render the full documentation and code examples of a web API method inside an IDE or developer tool.
- Extract structured browser compatibility query keys to check platform support via related APIs.
- Fetch technical prose in Markdown or plain text for processing in offline documentation readers or language models.
- Navigate MDN topic hierarchies using the document's breadcrumb parents and available translation links.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/developer-mozilla/get-document" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "Web/API/WebSocket/send"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `content_format` | string | No | How prose sections are returned: `markdown` (converted from the site's HTML, links made absolute), `text` (plain text) or `html` (the site's HTML as served). |
| `locale` | string | No | MDN content locale (the first path segment of a document URL). Defaults to en-US. |
| `max_chars` | number | No | Cap on the total characters of section content returned. Sections past the cap are dropped and `truncated` is true. |
| `slug` | string | No | Page path after `/docs/`, e.g. `Web/API/WebSockets_API` or `Web/HTTP/Guides/Proxy_servers_and_tunneling`. Give either `slug` or `url`. |
| `url` | string | No | A full MDN page URL or site-relative `mdn_url` (`/en-US/docs/...`); its locale wins over `locale`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "browser_compat_keys": [
    "api.WebSocket.send"
  ],
  "content_format": "markdown",
  "is_active": true,
  "is_translated": false,
  "locale": "en-US",
  "mdn_url": "/en-US/docs/Web/API/WebSocket/send",
  "modified": "2025-06-23T16:41:39.000Z",
  "observed_at_ms": 1798442791195,
  "page_title": "WebSocket: send() method - Web APIs | MDN",
  "page_type": "web-api-instance-method",
  "parents": [
    {
      "title": "Web",
      "uri": "/en-US/docs/Web"
    }
  ],
  "popularity": 0.003728144169658216,
  "sections": [
    {
      "bcd_query": null,
      "content": "> **Note:** This feature is available in [Web Workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API).\n\nThe **`WebSocket.send()`** method ...",
      "id": null,
      "is_h3": false,
      "specifications": null,
      "title": null,
      "type": "prose"
    }
  ],
  "short_title": "send()",
  "slug": "Web/API/WebSocket/send",
  "source": {
    "filename": "index.md",
    "folder": "en-us/web/api/websocket/send",
    "github_url": "https://github.com/mdn/content/blob/main/files/en-us/web/api/websocket/send/index.md",
    "last_commit_url": "https://github.com/mdn/content/commit/3e543cdfe8dddfb4774a64bf3decdcbab42a4111"
  },
  "source_url": "https://developer.mozilla.org/en-US/docs/Web/API/WebSocket/send/index.json",
  "summary": "The WebSocket.send() method enqueues the specified data\nto be transmitted to the server over the WebSocket connection, increasing the value of\nbufferedAmount...",
  "title": "WebSocket: send() method",
  "toc": [
    {
      "id": "syntax",
      "text": "Syntax"
    }
  ],
  "translations": [
    {
      "locale": "en-US",
      "native": "English (US)",
      "title": "WebSocket: send() method"
    }
  ],
  "truncated": false,
  "url": "https://developer.mozilla.org/en-US/docs/Web/API/WebSocket/send"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The main title of the documentation page. |
| `summary` | A brief introductory paragraph summarizing the documented feature. |
| `slug` | The relative path identifier for the document under the `/docs/` tree. |
| `browser_compat_keys[]` | Identifier keys used to look up browser compatibility data for features on this page. |
| `sections[].content` | The body text and code snippets of the section, formatted in Markdown, plain text, or HTML. |
| `sections[].id` | The HTML anchor identifier for the section header, or null if unassigned. |
| `parents[].uri` | The relative site path for an ancestor page in the documentation hierarchy. |
| `source.github_url` | The full URL to the Markdown source file on GitHub. |
| `truncated` | Boolean flag indicating whether sections were omitted because the `max_chars` threshold was exceeded. |

### Notes

- You must provide either `slug` (for example, `Web/API/WebSocket/send`) or `url`; if a full `url` is supplied, its locale segment overrides the `locale` parameter.
- Set `content_format` to `markdown`, `text`, or `html` to control how text inside `sections[].content` is returned.
- You can take keys from `browser_compat_keys` and query [developer-mozilla/get-browser-compat](get-browser-compat.md) to retrieve detailed support matrices.
- Use `max_chars` to cap the total character count across all returned sections; if content exceeds this limit, remaining sections are dropped and `truncated` is set to `true`.
- Data comes from MDN Web Docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/developer-mozilla/get-document.json`](../../../catalog/models/developer-mozilla/get-document.json) · Store page: https://www.sandbase.ai/model/developer-mozilla/get-document
