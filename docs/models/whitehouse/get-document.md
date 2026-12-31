# The White House Presidential Document Text API: pricing, parameters and code examples

`whitehouse/get-document` · data API · The White House Presidential · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/the-white-house-presidential.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=whitehouse%2Fget-document#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full text of a specific whitehouse.gov executive order, presidential action, briefing, or fact sheet.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=whitehouse%2Fget-document#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=whitehouse%2Fget-document#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "whitehouse/get-document", "url": "https://www.whitehouse.gov/presidential-actions/2026/12/establishing-the-national-compact-to-defeat-violent-crime/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('whitehouse/get-document', {'url': 'https://www.whitehouse.gov/presidential-actions/2026/12/establishing-the-national-compact-to-defeat-violent-crime/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("whitehouse/get-document", {
  "url": "https://www.whitehouse.gov/presidential-actions/2026/12/establishing-the-national-compact-to-defeat-violent-crime/"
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
	result, err := c.Run(ctx, "whitehouse/get-document", sandbase.Params{
		"url": "https://www.whitehouse.gov/presidential-actions/2026/12/establishing-the-national-compact-to-defeat-violent-crime/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/whitehouse/get-document` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Canonical https://www.whitehouse.gov/... URL.  |

## Details

The White House Presidential Get Document API returns the full body text and publication metadata for an official document published on whitehouse.gov. It takes a single canonical document URL as an input parameter, covering executive orders, presidential actions, briefings, and fact sheets.

### Use cases

- Extracting the complete text of an executive order for legal analysis or compliance tracking.
- Displaying the official summary and release timestamp of a presidential action within a newsfeed.
- Archiving official White House fact sheets and policy announcements in an internal regulatory database.
- Hydrating document metadata after obtaining document URLs from a search query.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/whitehouse/get-document" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.whitehouse.gov/presidential-actions/2026/12/establishing-the-national-compact-to-defeat-violent-crime/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Canonical https://www.whitehouse.gov/... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body": "Presidential Actions ESTABLISHING THE NATIONAL COMPACT TO DEFEAT VIOLENT CRIME Executive Orders December 10, 2026 Executive Order 14443 By the authority vest...",
  "published_date": "2026-12-10T11:14:28-05:00",
  "summary": "By the authority vested in me as President by the Constitution and the laws of the United States of America, it is hereby ordered: Section 1. Purpose. Every ...",
  "title": "ESTABLISHING THE NATIONAL COMPACT TO DEFEAT VIOLENT CRIME",
  "url": "https://www.whitehouse.gov/presidential-actions/2026/12/establishing-the-national-compact-to-defeat-violent-crime/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `body` | The full text content of the White House document as a single string. |
| `published_date` | The document publication timestamp in ISO 8601 format with timezone offset. |
| `summary` | A short introductory excerpt or summary of the document text. |
| `title` | The official title of the presidential document or announcement. |
| `url` | The canonical whitehouse.gov URL corresponding to the requested document. |

### Notes

- The `url` parameter requires a full canonical URL beginning with https://www.whitehouse.gov/.
- Use [whitehouse/list-actions](list-actions.md) or [whitehouse/search](search.md) to discover valid document URLs before calling this endpoint.
- The response returns plain text strings for both the `body` and `summary` fields.
- Data comes from The White House Presidential and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/whitehouse/get-document.json`](../../../catalog/models/whitehouse/get-document.json) · Store page: https://www.sandbase.ai/model/whitehouse/get-document
