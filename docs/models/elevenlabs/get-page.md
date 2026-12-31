# ElevenLabs Documentation Page Content API: pricing, parameters and code examples

`elevenlabs/get-page` · data API · ElevenLabs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/elevenlabs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=elevenlabs%2Fget-page#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read official guidance such as the models overview, latency tips, streaming or agent setup, ideally one section at a time.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "elevenlabs/get-page", "path": "overview/models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('elevenlabs/get-page', {'path': 'overview/models'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("elevenlabs/get-page", {
  "path": "overview/models"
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
	result, err := c.Run(ctx, "elevenlabs/get-page", sandbase.Params{
		"path": "overview/models",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/elevenlabs/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a docs URL, e.g. https://elevenlabs.io/docs/overview/models#eleven-v3. Pattern: ^https?://.  |
| `path` | string |  | Docs path such as `overview/models` (a `/docs/` prefix, `.md` suffix or `#anchor` is accepted).  |
| `section` | string |  | Heading text or anchor, e.g. `Models overview`.  |
| `max_chars` | number |  | Truncate `content`; whole text when omitted.  |

## Details

This API retrieves an ElevenLabs developer documentation page as clean Markdown from its underlying source file. Requests require either a docs path or a full elevenlabs.io URL, with optional parameters to target a specific section or truncate the returned text.

### Use cases

- Load official guides on topics like streaming latency or conversational agent setup.
- Inspect the document outline to navigate heading levels and anchor links.
- Fetch a specific section of documentation by heading name or anchor without downloading the full page.
- Retrieve truncated Markdown summaries of model specifications for quick contextual display.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/elevenlabs/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "overview/models"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Truncate `content`; whole text when omitted. |
| `path` | string | No | Docs path such as `overview/models` (a `/docs/` prefix, `.md` suffix or `#anchor` is accepted). |
| `section` | string | No | Heading text or anchor, e.g. `Models overview`. |
| `url` | string | No | Alternatively a docs URL, e.g. https://elevenlabs.io/docs/overview/models#eleven-v3. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chars": 74810,
  "content": "# Models\n\n> Learn about the models that power the ElevenLabs API.\n\n## Flagship models\n\n### Text to Speech\n\n#### [Eleven v4](/docs/overview/models#eleven-v4)\n...",
  "description": "Learn about the models that power the ElevenLabs API.",
  "markdown_url": "https://elevenlabs.io/docs/overview/models.md",
  "observed_at_ms": 1798477908655,
  "outline": [
    {
      "anchor": "flagship-models",
      "level": 2,
      "text": "Flagship models"
    }
  ],
  "path": "overview/models",
  "section": null,
  "title": "Models",
  "truncated": false,
  "url": "https://elevenlabs.io/docs/overview/models"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The title of the documentation page as a string. |
| `description` | The summary or subtitle describing the page content. |
| `content` | The documentation page content formatted in Markdown. |
| `chars` | The total character count of the returned Markdown content. |
| `truncated` | A boolean indicating whether the content was cut short by max_chars. |
| `outline[]` | List of headings found across the page. |
| `outline[].level` | The heading hierarchy level, such as 2 for an H2 or 3 for an H3. |
| `outline[].text` | The plain text displayed within the heading. |
| `outline[].anchor` | The URL fragment identifier corresponding to the heading. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the page was fetched. |

### Notes

- You can identify pages by setting `path` (such as `overview/models` with or without `.md`) or `url` (e.g. `https://elevenlabs.io/docs/overview/models`).
- Anchors can be included in the `path` or `url`, or specified via `section` using either the heading text or anchor slug to return only that subtree.
- To discover valid paths before retrieving page content, browse available documentation using [elevenlabs/list-pages](list-pages.md) or [elevenlabs/search-docs](search-docs.md).
- Data comes from ElevenLabs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/elevenlabs/get-page.json`](../../../catalog/models/elevenlabs/get-page.json) · Store page: https://www.sandbase.ai/model/elevenlabs/get-page
