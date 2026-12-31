# Hermes Agent Docs Page Content API: pricing, parameters and code examples

`nousresearch/get-page` · data API · Hermes Agent Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hermes-agent-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nousresearch%2Fget-page#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read primary Hermes Agent documentation: install and change, CLI and TUI, config.yaml, model providers, memory, skills, cron, the messaging gateway, security, plugins and the developer guide.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nousresearch%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nousresearch%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nousresearch/get-page", "path": "getting-started/installation"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nousresearch/get-page', {'path': 'getting-started/installation'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nousresearch/get-page", {
  "path": "getting-started/installation"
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
	result, err := c.Run(ctx, "nousresearch/get-page", sandbase.Params{
		"path": "getting-started/installation",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nousresearch/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a page URL, e.g. https://hermes-agent.nousresearch.com/docs/user-guide/features/memory#how-it-works. Pattern: ^https?://.  |
| `path` | string |  | Page path such as `user-guide/features/memory`, `zh-Hans/getting-started/quickstart` or `integrations/nous-portal#profile-setup`. A leading `docs/` and a `.md` suffix are accepted; `index` is the docs home.  |
| `section` | string |  | Heading text or anchor of the section to return, e.g. `How It Works` or `how-it-works`.  |
| `language` | string |  | Docs language. Defaults to `en`, or to the language named in the path or URL.  |
| `max_chars` | number |  | Cut `content` to this many characters. The whole page or section is returned when omitted.  |

## Details

This API returns the Markdown content, metadata, and heading outline for a single Hermes Agent documentation page. It requires either a documentation page path or a full documentation URL. You can optionally filter by a specific heading or anchor section, truncate content using a character limit, and specify a language.

### Use cases

- Fetching installation and configuration instructions for Hermes Agent.
- Retrieving a specific subsection of documentation by heading anchor without loading the entire page.
- Extracting the heading outline of a document to build a table of contents.
- Reading translated documentation in Simplified Chinese with automatic fallback to English.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nousresearch/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "getting-started/installation"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Docs language. Defaults to `en`, or to the language named in the path or URL. |
| `max_chars` | number | No | Cut `content` to this many characters. The whole page or section is returned when omitted. |
| `path` | string | No | Page path such as `user-guide/features/memory`, `zh-Hans/getting-started/quickstart` or `integrations/nous-portal#profile-setup`. A leading `docs/` and a `.md` suffix are accepted; `index` is the docs home. |
| `section` | string | No | Heading text or anchor of the section to return, e.g. `How It Works` or `how-it-works`. |
| `url` | string | No | Alternatively a page URL, e.g. https://hermes-agent.nousresearch.com/docs/user-guide/features/memory#how-it-works. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chars": 16950,
  "content": "# Installation\n\nGet Hermes Agent up and running in under two minutes!\n\n:::tip[Platform Support]\nFor the full platform support matrix (which OSes, distributio...",
  "description": "Install Hermes Agent with desktop bundles, source installers, Docker, Nix, or the Termux APT package",
  "language": "en",
  "observed_at_ms": 1798477931238,
  "outline": [
    {
      "anchor": "quick-install",
      "level": 2,
      "text": "Quick Install"
    }
  ],
  "path": "getting-started/installation",
  "section": null,
  "source_language": "en",
  "source_url": "https://raw.githubusercontent.com/NousResearch/hermes-agent/main/apps/docs/content/en/getting-started/installation.md",
  "title": "Installation",
  "truncated": false,
  "url": "https://hermesagent.com/docs/getting-started/installation"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The title of the page extracted from the front matter or primary heading. |
| `description` | The summary of the page extracted from the front matter. |
| `content` | The Markdown body text of the documentation page or selected section. |
| `chars` | The total character count of the returned content string. |
| `truncated` | A boolean indicating whether the content was shortened by the max_chars parameter. |
| `outline[].text` | The display text for a section heading. |
| `outline[].level` | The depth level of the heading, such as 2 for an H2 or 3 for an H3. |
| `outline[].anchor` | The URL slug anchor for linking directly to the heading. |
| `observed_at_ms` | A Unix timestamp in milliseconds indicating when the page source was captured. |

### Notes

- Accepts either a relative path (with an optional 'docs/' prefix or '.md' suffix) or a full page URL.
- Passing a heading string or slug into 'section'—or including an anchor in the 'url'—returns only that section and its child headings.
- Unknown pages or invalid section anchors return a 'not_found' status.
- To discover valid documentation paths before requesting full content, use [nousresearch/list-pages](list-pages.md) or [nousresearch/search-docs](search-docs.md).
- Data comes from Hermes Agent Docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nousresearch/get-page.json`](../../../catalog/models/nousresearch/get-page.json) · Store page: https://www.sandbase.ai/model/nousresearch/get-page
