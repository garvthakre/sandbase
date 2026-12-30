# Office of the US Trade Representative List Press Releases API: pricing, parameters and code examples

`ustr/list-press-releases` · data API · Office of the US Trade Representative · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/office-of-the-us-trade-representative.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ustr%2Flist-press-releases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Tracking latest Office of the US Trade Representative press releases, tariff announcements, and trade policy statements.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ustr%2Flist-press-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ustr%2Flist-press-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ustr/list-press-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ustr/list-press-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ustr/list-press-releases", {});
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
	result, err := c.Run(ctx, "ustr/list-press-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ustr/list-press-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items to return (default 20, max 50).  |
| `query` | string |  | Optional case-insensitive keyword filter across title and summary.  |

## Details

This endpoint returns recent press releases, official statements, and tariff announcements published by the Office of the United States Trade Representative. It accepts optional parameters to limit the number of returned records and to filter releases by keyword across titles and summaries.

### Use cases

- Monitor new tariff updates, trade policy changes, and enforcement actions.
- Feed official USTR statements into internal compliance or market intelligence pipelines.
- Filter public announcements for mentions of specific partner countries, industries, or agreements.
- Archive government trade releases for legal and macroeconomic research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ustr/list-press-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum items to return (default 20, max 50). |
| `query` | string | No | Optional case-insensitive keyword filter across title and summary. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "feed_url": "https://ustr.gov/rss.xml",
  "items": [
    {
      "author": "drupal_admin",
      "published_date": "Mon, 20 Jul 2009 18:28:39 +0000",
      "summary": "Weekly Trade Focus: APEC Every week, the USTR website will explore a new trade topic, with background information and current trade data. On July 21 and 22, ...",
      "title": "Weekly Trade Focus: APEC",
      "url": "https://ustr.gov/about-us/policy-offices/press-office/blog/weekly-trade-focus-apec"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of feed items returned in the response. |
| `feed_url` | Source URL of the USTR RSS feed. |
| `items` | List of press release items matching the request. |
| `items[].author` | Account username or attribution string for the author who posted the entry. |
| `items[].published_date` | Publication date and time formatted as an RFC 822 timestamp (e.g., 'Mon, 20 Jul 2009 18:28:39 +0000'). |
| `items[].summary` | Short plain-text summary or excerpt of the press release content. |
| `items[].title` | Headline or title of the press release. |
| `items[].url` | Canonical web address linking to the full release on ustr.gov. |

### Notes

- The limit parameter defaults to 20 and accepts a maximum value of 50 items.
- The query parameter applies a case-insensitive search filter across both title and summary fields.
- To retrieve specific trade agreement materials referenced in releases, refer to [ustr/list-free-trade-agreements](list-free-trade-agreements.md) or [ustr/get-document](get-document.md).
- Data comes from Office of the US Trade Representative and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ustr/list-press-releases.json`](../../../catalog/models/ustr/list-press-releases.json) · Store page: https://www.sandbase.ai/model/ustr/list-press-releases
