# Higgsfield Get Help Article API: pricing, parameters and code examples

`higgsfield/get-help-article` · data API · Higgsfield · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/higgsfield.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=higgsfield%2Fget-help-article#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull Higgsfield help-center articles in Markdown using a target URL. Retrieve structured metadata, body text, section headings, links, and FAQ items.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=higgsfield%2Fget-help-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=higgsfield%2Fget-help-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "higgsfield/get-help-article", "url": "https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('higgsfield/get-help-article', {'url': 'https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("higgsfield/get-help-article", {
  "url": "https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent"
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
	result, err := c.Run(ctx, "higgsfield/get-help-article", sandbase.Params{
		"url": "https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/higgsfield/get-help-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Help-center article URL, e.g. https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent (a trailing .md is accepted).  |
| `max_chars` | number |  | Cut content to about this many characters at a paragraph or word boundary; omit for the full article.  |

## Details

This API retrieves a single Higgsfield help-center article in Markdown format using its URL. It returns structured article metadata, the body text, section headings, embedded links, and associated FAQ items. You can optionally supply a maximum character limit to truncate long articles.

### Use cases

- Look up step-by-step setup guides for connecting Higgsfield's MCP server to AI agents like Claude, ChatGPT, or Cursor.
- Ingest official help documentation and FAQ pairs into internal customer support tools or chatbots.
- Verify documented rules for credit usage, plan capabilities, and refund policies.
- Extract lists of links and subheadings from guide pages for documentation indexing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/higgsfield/get-help-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Cut content to about this many characters at a paragraph or word boundary; omit for the full article. |
| `url` | string | Yes | Help-center article URL, e.g. https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent (a trailing .md is accepted). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": "Higgsfield",
  "category": "Integrations",
  "category_slug": "integrations",
  "chars": 9515,
  "content": "Higgsfield connects to Claude, ChatGPT, Cursor, and other MCP-compatible agents, with no API key. In Claude, add a custom connector with the URL [https://mcp...",
  "date": "2026-12-26T03:24:33Z",
  "description": "Learn how to connect Higgsfield to Claude, ChatGPT, Cursor, and other AI agents, and what each one can generate through MCP.",
  "faq": [
    {
      "answer": "Yes. The same Higgsfield account can be connected in Claude, ChatGPT, Cursor, and other agents simultaneously.",
      "question": "Can I connect Higgsfield in several agents at the same time?"
    }
  ],
  "headings": [
    "What do I need before connecting?"
  ],
  "links": [
    {
      "text": "https://mcp.higgsfield.ai/mcp",
      "url": "https://mcp.higgsfield.ai/mcp"
    }
  ],
  "markdown_url": "https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent.md",
  "observed_at_ms": 1798477900975,
  "reading_minutes": 8,
  "slug": "how-do-i-connect-higgsfield-to-ai-agent",
  "title": "How do I connect Higgsfield to Claude, ChatGPT, or another AI agent?",
  "truncated": false,
  "url": "https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The headline of the help-center article. |
| `category` | The primary category name the article belongs to, such as Integrations. |
| `content` | The main body text of the article formatted as Markdown. |
| `date` | The publication or update timestamp in ISO 8601 format. |
| `headings[]` | Section headings extracted from the article text. |
| `faq[].question` | The question text of an FAQ item associated with the article. |
| `faq[].answer` | The answer text corresponding to an FAQ question. |
| `links[].url` | A destination URL referenced inside the article body. |
| `reading_minutes` | Estimated reading time for the full article in minutes. |
| `truncated` | A boolean indicating whether the content was shortened by the max_chars parameter. |

### Notes

- The url parameter accepts official Higgsfield help center links, with or without a trailing .md suffix.
- Use max_chars to truncate content near paragraph or word boundaries; omit it to receive the full article.
- To review product tier structures and plan limits alongside support guides, query [higgsfield/get-pricing](get-pricing.md).
- Data comes from Higgsfield and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/higgsfield/get-help-article.json`](../../../catalog/models/higgsfield/get-help-article.json) · Store page: https://www.sandbase.ai/model/higgsfield/get-help-article
