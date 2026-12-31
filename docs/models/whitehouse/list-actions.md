# The White House Presidential Recent Actions API: pricing, parameters and code examples

`whitehouse/list-actions` · data API · The White House Presidential · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/the-white-house-presidential.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=whitehouse%2Flist-actions#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Tracking the latest US Executive Orders, Presidential Actions, White House fact sheets, and briefings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=whitehouse%2Flist-actions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=whitehouse%2Flist-actions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "whitehouse/list-actions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('whitehouse/list-actions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("whitehouse/list-actions", {});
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
	result, err := c.Run(ctx, "whitehouse/list-actions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/whitehouse/list-actions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items to return (default 20, max 50).  |
| `query` | string |  | Optional case-insensitive keyword filter across title, summary, and categories.  |
| `section` | string |  | White House RSS section to list (defaults to presidential-actions).  |

## Details

This API retrieves recent official White House publications, such as presidential actions, executive orders, memoranda, and press statements. It accepts optional filters for publication section, keyword search across content and categories, and a maximum count of items to return.

### Use cases

- Monitoring newly signed Executive Orders and Presidential Memoranda for legal and regulatory compliance.
- Alerting policy teams whenever White House actions or statements mention specific keywords or agencies.
- Ingesting the latest White House briefings and fact sheets into automated media monitoring pipelines.
- Displaying recent federal executive actions within public-policy dashboards or internal research portals.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/whitehouse/list-actions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum items to return (default 20, max 50). |
| `query` | string | No | Optional case-insensitive keyword filter across title, summary, and categories. |
| `section` | string | No | White House RSS section to list (defaults to presidential-actions). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "feed_url": "https://www.whitehouse.gov/presidential-actions/feed/",
  "items": [
    {
      "categories": [
        "Presidential Actions"
      ],
      "published_date": "Thu, 24 Dec 2026 17:30:00 +0000",
      "summary": "MEMORANDUM FOR THE SECRETARY OF COMMERCE THE SECRETARY OF LABOR THE DIRECTOR OF THE OFFICE OF MANAGEMENT AND BUDGET THE ASSISTANT TO THE PRESIDENT FOR DOMEST...",
      "title": "Protecting American Workers from the Corporate Offshoring of White-Collar Jobs",
      "url": "https://www.whitehouse.gov/presidential-actions/2026/12/protecting-american-workers-from-the-corporate-offshoring-of-white-collar-jobs/"
    }
  ],
  "section": "presidential-actions"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of items returned in the response array. |
| `feed_url` | The source RSS feed URL corresponding to the requested White House section. |
| `section` | The identifier of the White House section queried, such as presidential-actions. |
| `items[]` | A list of recent publication entries matching the section and query parameters. |
| `items[].title` | The official title or headline of the publication. |
| `items[].url` | The direct canonical URL to the publication on whitehouse.gov. |
| `items[].published_date` | The publication date and time represented as an RFC 822 timestamp string. |
| `items[].summary` | A text excerpt or introductory snippet of the document content. |
| `items[].categories[]` | Taxonomy labels assigned to the document, indicating document types such as Executive Orders or Presidential Memoranda. |

### Notes

- The limit parameter accepts integer values from 1 up to a maximum of 50, defaulting to 20 if omitted.
- The query parameter applies a case-insensitive substring search across title, summary, and categories fields.
- To retrieve the full article body of an item found in the list, pass its URL to [whitehouse/get-document](get-document.md).
- For broad historical discovery across older documents beyond recent feed items, use [whitehouse/search](search.md).
- Data comes from The White House Presidential and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/whitehouse/list-actions.json`](../../../catalog/models/whitehouse/list-actions.json) · Store page: https://www.sandbase.ai/model/whitehouse/list-actions
