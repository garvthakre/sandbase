# Bambu Lab Wiki Page API: pricing, parameters and code examples

`bambulab/wiki-page` · data API · Bambu Lab · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bambu-lab.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bambulab%2Fwiki-page#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Reading a guide found with search_wiki or pasted as a wiki.bambulab.com link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bambulab%2Fwiki-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bambulab%2Fwiki-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bambulab/wiki-page", "path": "a1/maintenance/lubricate-y-axis"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bambulab/wiki-page', {'path': 'a1/maintenance/lubricate-y-axis'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bambulab/wiki-page", {
  "path": "a1/maintenance/lubricate-y-axis"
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
	result, err := c.Run(ctx, "bambulab/wiki-page", sandbase.Params{
		"path": "a1/maintenance/lubricate-y-axis",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bambulab/wiki-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A wiki page address, e.g. https://wiki.bambulab.com/en/p2s/maintenance/lubricate-x-y-z-axis. Give url or path, not both.  |
| `path` | string |  | The part after the language, e.g. p2s/maintenance/lubricate-x-y-z-axis.  |
| `language` | string |  | Language to read with path; default en. A url already names its language.  |

## Details

This API retrieves the full content of a single Bambu Lab wiki page formatted as Markdown, including metadata, structured headings, images with captions, and embedded video links. Requests require either a complete wiki URL or a page path, with an optional language parameter.

### Use cases

- Displaying step-by-step printer maintenance guides inside a workshop companion app.
- Fetching troubleshooting steps and HMS error code definitions for automated support bots.
- Tracking printer firmware release notes and version histories over time.
- Rendering localized hardware documentation in any of the 22 supported wiki languages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bambulab/wiki-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "a1/maintenance/lubricate-y-axis"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Language to read with path; default en. A url already names its language. |
| `path` | string | No | The part after the language, e.g. p2s/maintenance/lubricate-x-y-z-axis. |
| `url` | string | No | A wiki page address, e.g. https://wiki.bambulab.com/en/p2s/maintenance/lubricate-x-y-z-axis. Give url or path, not both. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "created_at": "2024-01-25T03:55:18.745Z",
  "description": "This guide explains how to lubricate the Y-axis of the A1 series printers.",
  "headings": [
    {
      "level": 2,
      "text": "Introduction",
      "url": "https://wiki.bambulab.com/en/a1/maintenance/lubricate-y-axis#introduction"
    }
  ],
  "images": [
    {
      "alt": null,
      "caption": "before lubrication",
      "url": "https://wiki.bambulab.com/a1/manual/lubricate-y/%E6%B6%A6%E6%BB%91%E5%89%8D.png"
    }
  ],
  "language": "en",
  "markdown": "## Introduction\n\nThe Y-axis of A1 utilizes a full-metal guide wheel, and this guide rail system ensures that users do not need to frequently adjust the motio...",
  "observed_at_ms": 1798477312167,
  "path": "a1/maintenance/lubricate-y-axis",
  "title": "Guide on how to lubricate the A1 Y-axis guide rail",
  "updated_at": "2026-12-23T02:15:47.946Z",
  "url": "https://wiki.bambulab.com/en/a1/maintenance/lubricate-y-axis",
  "videos": [
    "https://www.youtube.com/watch?v=fF-EUULEqpg"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The primary title of the wiki page. |
| `markdown` | The full body of the wiki article formatted as Markdown text. |
| `headings[].level` | The heading level represented as an integer, such as 2 for an H2 element. |
| `headings[].text` | The text content of the heading. |
| `images[].caption` | The text caption displayed below the image, or null if no caption exists. |
| `images[].url` | The direct URL to the hosted image asset. |
| `videos[]` | External video URLs embedded within the guide, such as YouTube links. |
| `created_at` | The ISO 8601 timestamp when the wiki article was first published. |
| `updated_at` | The ISO 8601 timestamp when the wiki article was last modified. |

### Notes

- Provide either url or path in the request body, not both.
- When using path, language specifies the translation code (defaults to en); url values already contain their target language.
- Article paths and URLs can be discovered by querying [bambulab/search-wiki](search-wiki.md).
- Data comes from Bambu Lab and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bambulab/wiki-page.json`](../../../catalog/models/bambulab/wiki-page.json) · Store page: https://www.sandbase.ai/model/bambulab/wiki-page
