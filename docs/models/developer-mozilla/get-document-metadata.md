# MDN Web Docs Get Document Metadata API: pricing, parameters and code examples

`developer-mozilla/get-document-metadata` · data API · MDN Web Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mdn-web-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=developer-mozilla%2Fget-document-metadata#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Check a page's translations, last change or source file, or resolve a redirecting slug to its canonical URL, without downloading the body.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=developer-mozilla%2Fget-document-metadata#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=developer-mozilla%2Fget-document-metadata#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "developer-mozilla/get-document-metadata", "slug": "Web/API/WebSockets_API"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('developer-mozilla/get-document-metadata', {'slug': 'Web/API/WebSockets_API'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("developer-mozilla/get-document-metadata", {
  "slug": "Web/API/WebSockets_API"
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
	result, err := c.Run(ctx, "developer-mozilla/get-document-metadata", sandbase.Params{
		"slug": "Web/API/WebSockets_API",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/developer-mozilla/get-document-metadata` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A full MDN page URL or site-relative `mdn_url`; its locale wins over `locale`.  |
| `slug` | string |  | Page path after `/docs/`. Give either `slug` or `url`.  |
| `locale` | string |  | MDN content locale (the first path segment of a document URL). Defaults to en-US.  |

## Details

This API returns metadata for an individual MDN Web Docs article without downloading the full document body. Requests require either a page `slug` or a full MDN `url`, with an optional `locale` parameter that defaults to `en-US`.

### Use cases

- Resolve outdated or redirected MDN document paths to their canonical URL and active status.
- Inspect available language translations for an article before requesting translated content.
- Track document freshness by reading the last-modified timestamp and underlying GitHub commit URL.
- Retrieve browser compatibility feature keys linked to an article to query compatibility matrices.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/developer-mozilla/get-document-metadata" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "Web/API/WebSockets_API"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | MDN content locale (the first path segment of a document URL). Defaults to en-US. |
| `slug` | string | No | Page path after `/docs/`. Give either `slug` or `url`. |
| `url` | string | No | A full MDN page URL or site-relative `mdn_url`; its locale wins over `locale`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "browser_compat_keys": [
    "api.WebSocket"
  ],
  "hash": "7f1aee1157a11c92a2fdd9ae66d102b04b680a54c65560dee4364528d22b734a",
  "is_active": true,
  "is_translated": false,
  "locale": "en-US",
  "mdn_url": "/en-US/docs/Web/API/WebSockets_API",
  "modified": "2026-11-12T19:19:59.000Z",
  "observed_at_ms": 1798442798623,
  "page_title": "WebSocket API (WebSockets) - Web APIs | MDN",
  "page_type": "web-api-overview",
  "parents": [
    {
      "title": "Web",
      "uri": "/en-US/docs/Web"
    }
  ],
  "popularity": 0.05746541510174957,
  "short_title": "WebSocket API (WebSockets)",
  "slug": "Web/API/WebSockets_API",
  "source": {
    "filename": "index.md",
    "folder": "en-us/web/api/websockets_api",
    "github_url": "https://github.com/mdn/content/blob/main/files/en-us/web/api/websockets_api/index.md",
    "last_commit_url": "https://github.com/mdn/content/commit/f81527232ae480626f8cec10a7d2775a698be30a"
  },
  "source_url": "https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/metadata.json",
  "summary": "The WebSocket API makes it possible to open a two-way interactive communication session between the user's browser and a server. With this API, you can send ...",
  "title": "WebSocket API (WebSockets)",
  "translations": [
    {
      "locale": "en-US",
      "native": "English (US)",
      "title": "WebSocket API (WebSockets)"
    }
  ],
  "url": "https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The primary heading and document title of the MDN page. |
| `summary` | A short introductory description summarizing the topic covered on the page. |
| `mdn_url` | The canonical site-relative URL path of the document. |
| `modified` | The date and time the document content was last updated, formatted as an ISO 8601 string. |
| `popularity` | A floating-point score representing the relative page view traffic of the article. |
| `browser_compat_keys[]` | Identifier strings used to link the document to its corresponding browser compatibility data entries. |
| `parents[].uri` | Site-relative URL path for a parent document in the breadcrumb hierarchy. |
| `source.github_url` | Direct URL to the markdown source file in the official MDN GitHub repository. |
| `translations[].locale` | Locale code for an available translation of the document, such as 'de' or 'es'. |

### Notes

- You must provide either `slug` or `url`; when `url` is specified, its embedded locale segment overrides the `locale` parameter.
- This endpoint excludes the article body content; call [developer-mozilla/get-document](get-document.md) if you need the full HTML or markdown text.
- Keys in `browser_compat_keys` correspond to query targets used by [developer-mozilla/get-browser-compat](get-browser-compat.md).
- Data comes from MDN Web Docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/developer-mozilla/get-document-metadata.json`](../../../catalog/models/developer-mozilla/get-document-metadata.json) · Store page: https://www.sandbase.ai/model/developer-mozilla/get-document-metadata
