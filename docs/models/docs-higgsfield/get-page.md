# Higgsfield API Docs Get Page API: pricing, parameters and code examples

`docs-higgsfield/get-page` · data API · Higgsfield API Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/higgsfield-api-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=docs-higgsfield%2Fget-page#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read primary Higgsfield API documentation: quickstart, authentication, request lifecycle, polling, webhooks, file uploads, errors, rate limits, billing and retention, SDKs, or a model workflow page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=docs-higgsfield%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=docs-higgsfield%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "docs-higgsfield/get-page", "path": "how-to/webhooks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('docs-higgsfield/get-page', {'path': 'how-to/webhooks'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("docs-higgsfield/get-page", {
  "path": "how-to/webhooks"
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
	result, err := c.Run(ctx, "docs-higgsfield/get-page", sandbase.Params{
		"path": "how-to/webhooks",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/docs-higgsfield/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a page URL, e.g. https://docs.higgsfield.ai/docs/how-to/webhooks#delivery-and-retries. Pattern: ^https?://.  |
| `path` | string |  | Page path such as quickstart, how-to/webhooks or concepts/polling.md#retry-decisions. A leading docs/ and .md are accepted; index is the overview page.  |
| `section` | string |  | Heading text or anchor of the section to return, e.g. Delivery and retries or delivery-and-retries.  |
| `max_chars` | number |  | Cut content to this many characters. The whole page or section is returned when omitted.  |

## Details

This API retrieves a single documentation page or section from Higgsfield API docs in clean Markdown format. It accepts a documentation path or a full docs.higgsfield.ai URL, with optional parameters to target specific headings or limit character counts. Responses include the Markdown content alongside page metadata and a structured heading outline.

### Use cases

- Fetch implementation instructions for features like authentication, polling, or webhooks.
- Retrieve an outline of a documentation page before fetching specific subsections.
- Extract exact error codes, rate limit details, and retention policies directly into tool prompts.
- Load reference guides for client SDKs and model integration workflows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/docs-higgsfield/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "how-to/webhooks"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Cut content to this many characters. The whole page or section is returned when omitted. |
| `path` | string | No | Page path such as quickstart, how-to/webhooks or concepts/polling.md#retry-decisions. A leading docs/ and .md are accepted; index is the overview page. |
| `section` | string | No | Heading text or anchor of the section to return, e.g. Delivery and retries or delivery-and-retries. |
| `url` | string | No | Alternatively a page URL, e.g. https://docs.higgsfield.ai/docs/how-to/webhooks#delivery-and-retries. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chars": 6900,
  "content": "# Webhooks\n\n> Receive terminal generation results without continuous polling.\n\nPass an HTTPS endpoint in the `hf_webhook` query parameter when submitting gen...",
  "description": "Receive terminal generation results without continuous polling.",
  "markdown_url": "https://docs.higgsfield.ai/docs/how-to/webhooks.md",
  "observed_at_ms": 1798477998730,
  "outline": [
    {
      "anchor": "configure-a-webhook",
      "level": 2,
      "text": "Configure a webhook"
    }
  ],
  "path": "how-to/webhooks",
  "section": null,
  "title": "Webhooks",
  "truncated": false,
  "url": "https://docs.higgsfield.ai/docs/how-to/webhooks"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `chars` | Total character count of the returned Markdown content as an integer. |
| `content` | The documentation page or selected section rendered as clean Markdown text. |
| `description` | Short summary or subtitle of the documentation page. |
| `markdown_url` | The direct URL to the source Markdown file on docs.higgsfield.ai. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the document was fetched. |
| `outline[].anchor` | The URL slug identifier for linking directly to the heading. |
| `outline[].level` | Heading depth in the Markdown hierarchy, where 2 corresponds to an H2 tag. |
| `outline[].text` | The display text of the heading. |
| `title` | The primary title of the documentation page. |
| `truncated` | Boolean flag indicating whether the content was cut off due to the max_chars parameter. |

### Notes

- To discover available documentation paths before querying pages, use [docs-higgsfield/list-pages](list-pages.md) or [docs-higgsfield/search-docs](search-docs.md).
- You can target individual sections using the 'section' parameter with heading text or an anchor, or by including a hash fragment in the 'path' or 'url' fields.
- Passing 'max_chars' truncates the 'content' string to that character limit and sets 'truncated' to true.
- Non-existent pages or invalid section anchors return a not_found error.
- Data comes from Higgsfield API Docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/docs-higgsfield/get-page.json`](../../../catalog/models/docs-higgsfield/get-page.json) · Store page: https://www.sandbase.ai/model/docs-higgsfield/get-page
