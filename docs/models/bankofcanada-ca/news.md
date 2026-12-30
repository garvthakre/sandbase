# Bank of Canada News API: pricing, parameters and code examples

`bankofcanada-ca/news` · data API · Bank of Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bank-of-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bankofcanada-ca%2Fnews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Recent Bank of Canada news or publications, a press release list, upcoming speeches and events, or paging back through the archive.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bankofcanada-ca%2Fnews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bankofcanada-ca%2Fnews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bankofcanada-ca/news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bankofcanada-ca/news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bankofcanada-ca/news", {});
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
	result, err := c.Run(ctx, "bankofcanada-ca/news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bankofcanada-ca/news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Feed page, ten items each. Default 1. A page past the end is an empty result.  |
| `query` | string |  | Words that must all appear in an item's title or description, applied within the page.  |
| `category` | string |  | Default press_releases.  |

## Details

This API retrieves official publications, announcements, and media releases from the Bank of Canada. It returns ten items per page sorted by newest first, spanning categories such as policy rate decisions, speeches, and research papers. Requests accept optional parameters for feed category, page number, and in-page keyword filtering.

### Use cases

- Monitor official press releases for central bank policy rate announcements and adjustments.
- Track upcoming speeches, media advisories, and public events featuring Bank of Canada officials.
- Archive and reference historical staff working papers, Monetary Policy Reports, and Financial Stability Reports.
- Extract direct links to published survey summaries, such as the Business Outlook Survey.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bankofcanada-ca/news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Default press_releases. |
| `page` | number | No | Feed page, ten items each. Default 1. A page past the end is an empty result. |
| `query` | string | No | Words that must all appear in an item's title or description, applied within the page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: Bank of Canada",
  "category": "press_releases",
  "category_label": "Press releases (including policy rate announcements)",
  "has_more": true,
  "item_count": 10,
  "items": [
    {
      "description": "The Bank of Canada today increased its target for the overnight rate by 25 basis points to 2.75%, with the Bank Rate at 3% and the deposit rate at 2.70%.",
      "occurrence_date": "2026-12-09",
      "published_at": "2026-12-09T09:47:11+00:00",
      "title": "Bank of Canada raises the policy rate by 25 basis points to 2¾%",
      "type": "Announcement",
      "url": "https://www.bankofcanada.ca/2026/12/fad-press-release-2026-12-09/"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798474915031,
  "page": 1,
  "page_item_count": 10,
  "query": null,
  "source_url": "https://www.bankofcanada.ca/content_type/press-releases/feed/",
  "terms_url": "https://www.bankofcanada.ca/terms/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The machine-readable identifier for the publication category queried, such as 'press_releases'. |
| `page` | The current page number of the results, represented as an integer. |
| `has_more` | Boolean flag indicating whether additional pages of results exist beyond the current page. |
| `next_page` | The integer page number for the subsequent batch of results, or null if no further pages exist. |
| `items[].title` | The headline or title of the published news item or report. |
| `items[].description` | A short summary or excerpt of the announcement text. |
| `items[].published_at` | The publication timestamp in ISO 8601 format with UTC offset. |
| `items[].occurrence_date` | The date of the event or announcement in YYYY-MM-DD format. |
| `items[].url` | The direct web URL to the full article or report on the Bank of Canada website. |
| `items[].type` | The classification of the item, such as 'Announcement'. |

### Notes

- Results return 10 items per page; requesting a `page` number beyond the available archive returns an empty item list.
- The `query` parameter filters results by checking if all specified words match within each item's title or description, applied strictly to the current page.
- For structured schedule data on interest rate decisions rather than general text news, see the [bankofcanada-ca/rate-announcements](rate-announcements.md) API.
- Data comes from Bank of Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bankofcanada-ca/news.json`](../../../catalog/models/bankofcanada-ca/news.json) · Store page: https://www.sandbase.ai/model/bankofcanada-ca/news
