# Office of the Comptroller Banking Bulletins API: pricing, parameters and code examples

`occ/list-bulletins` · data API · Office of the Comptroller · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/office-of-the-comptroller.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=occ%2Flist-bulletins#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking recent Office of the Comptroller of the Currency banking bulletins and regulatory guidance.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=occ%2Flist-bulletins#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=occ%2Flist-bulletins#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "occ/list-bulletins"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('occ/list-bulletins', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("occ/list-bulletins", {});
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
	result, err := c.Run(ctx, "occ/list-bulletins", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/occ/list-bulletins` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum bulletins to return (default 10, max 50).  |
| `query` | string |  | Optional case-insensitive keyword filter matched against title, description, and categories.  |

## Details

This API retrieves recent banking bulletins and regulatory guidance published by the Office of the Comptroller of the Currency (OCC). It accepts an optional keyword filter and a result limit parameter. Returned records include publication dates, topical categories, summaries, and direct links to the official documents.

### Use cases

- Tracking new OCC regulatory policies and supervisory guidance for national banks.
- Filtering recent bulletins by keyword to identify regulatory updates affecting specific topics like mortgage disclosure or licensing.
- Auditing banking compliance procedures against newly issued federal supervisory statements.
- Aggregating OCC regulatory releases alongside updates from [occ/list-news](list-news.md) for compliance tracking dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/occ/list-bulletins" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum bulletins to return (default 10, max 50). |
| `query` | string | No | Optional case-insensitive keyword filter matched against title, description, and categories. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feed_title": "OCC Bulletins",
  "items": [
    {
      "author": "Office of the Comptroller of the Currency",
      "bulletin_id": "bulletin-2026-67",
      "categories": [
        "Genius Act"
      ],
      "description": "The Office of the Comptroller of the Currency (OCC) final regulations implementing the Guiding and Establishing National Innovation for U.S. Stablecoins Act ...",
      "published_at": "22 Dec 2026 18:00:00 -0500",
      "title": "GENIUS Act: Operational Backstop Requirement",
      "url": "https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-67.html"
    }
  ],
  "source_url": "https://www.occ.gov/rss/occ_bulletins.xml",
  "total_in_feed": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed_title` | Title of the originating bulletin feed, typically 'OCC Bulletins'. |
| `source_url` | URL of the official OCC RSS feed from which bulletins are gathered. |
| `total_in_feed` | Total number of bulletin items found in the current source feed. |
| `items[].bulletin_id` | Unique OCC bulletin identifier formatted as 'bulletin-YYYY-NN'. |
| `items[].title` | Title or headline of the OCC bulletin. |
| `items[].description` | Brief summary describing the regulatory guidance or announcement. |
| `items[].published_at` | Publication date and time formatted in RFC 2822 with a timezone offset (e.g., '22 Dec 2026 18:00:00 -0500'). |
| `items[].categories[]` | Subject or regulatory classification assigned to the bulletin. |
| `items[].url` | Direct URL to the complete bulletin announcement on the official OCC website. |

### Notes

- The `limit` parameter sets the maximum number of items returned, defaulting to 10 with a maximum limit of 50.
- The `query` parameter executes a case-insensitive search across the `title`, `description`, and `categories` fields.
- For formal disciplinary actions and orders rather than general supervisory guidance, use [occ/search-enforcement-actions](search-enforcement-actions.md).
- Data comes from Office of the Comptroller and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/occ/list-bulletins.json`](../../../catalog/models/occ/list-bulletins.json) · Store page: https://www.sandbase.ai/model/occ/list-bulletins
