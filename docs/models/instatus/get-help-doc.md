# Instatus Help Document API: pricing, parameters and code examples

`instatus/get-help-doc` · data API · Instatus · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/instatus.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=instatus%2Fget-help-doc#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading a specific Instatus Help or API documentation page by path or URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=instatus%2Fget-help-doc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=instatus%2Fget-help-doc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "instatus/get-help-doc", "path": "/help/api/audience-groups"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('instatus/get-help-doc', {'path': '/help/api/audience-groups'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("instatus/get-help-doc", {
  "path": "/help/api/audience-groups"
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
	result, err := c.Run(ctx, "instatus/get-help-doc", sandbase.Params{
		"path": "/help/api/audience-groups",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/instatus/get-help-doc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full Instatus Help URL such as 'https://instatus.com/help/api/audience-groups'.  |
| `path` | string |  | Help doc path such as '/help/api/audience-groups' or 'api/audience-groups'.  |

## Details

The Instatus Get Help Doc API retrieves the full content and metadata of a single Instatus help center or API reference article. It accepts either a relative documentation path or a complete Instatus URL as an input. The response includes the page title, summary description, section headings, updated date, and raw text body.

### Use cases

- Displaying specific Instatus API endpoint documentation directly inside an internal developer portal.
- Indexing Instatus documentation pages into an internal search engine or knowledge base.
- Checking the last updated timestamp of an Instatus help article to detect documentation drift.
- Feeding Instatus documentation content into an automated support bot or AI assistant.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/instatus/get-help-doc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "/help/api/audience-groups"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | No | Help doc path such as '/help/api/audience-groups' or 'api/audience-groups'. |
| `url` | string | No | Full Instatus Help URL such as 'https://instatus.com/help/api/audience-groups'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content": "Product\n\nCustomers\n\nPricing\n\nResources\n\nLogs\n\nAPM\n\nOpenTelemetry\n\nReal users\n\nCron monitoring\n\nSSL monitoring\n\nPrivate status pages\n\nIncident management\n\nSla...",
  "description": "The default page number is 1. The default per_page number is 50 and the maximum is 100 items per page.",
  "headings": [
    "Get all your status page audience groups"
  ],
  "path": "/help/api/audience-groups",
  "title": "Audience Groups API Reference",
  "updated_at": "2026-06-10",
  "url": "https://instatus.com/help/api/audience-groups"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The title of the help or API documentation article. |
| `description` | A brief summary or excerpt describing the contents of the documentation page. |
| `content` | The full text content of the documentation article, formatted as plain text with newline characters. |
| `headings[]` | A list of section headings found throughout the documentation page. |
| `path` | The relative URL path of the documentation article. |
| `url` | The full canonical URL of the documentation article. |
| `updated_at` | The date when the documentation article was last modified, formatted as YYYY-MM-DD. |

### Notes

- You can target an article by passing either a relative path like '/help/api/audience-groups' in the 'path' parameter or a complete URL in the 'url' parameter.
- To discover available document paths to query with this endpoint, use [instatus/list-help-docs](list-help-docs.md).
- Dates are returned as ISO 8601 calendar date strings without time components.
- Data comes from Instatus and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/instatus/get-help-doc.json`](../../../catalog/models/instatus/get-help-doc.json) · Store page: https://www.sandbase.ai/model/instatus/get-help-doc
