# Agenzia delle Entrate News RSS Feed API: pricing, parameters and code examples

`agenziaentrate-gov-it/list-news-rss` · data API · Agenzia delle Entrate · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/agenzia-delle-entrate.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=agenziaentrate-gov-it%2Flist-news-rss#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To get the latest official press releases and portal announcements from Agenzia delle Entrate.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=agenziaentrate-gov-it%2Flist-news-rss#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=agenziaentrate-gov-it%2Flist-news-rss#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "agenziaentrate-gov-it/list-news-rss"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('agenziaentrate-gov-it/list-news-rss', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("agenziaentrate-gov-it/list-news-rss", {});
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
	result, err := c.Run(ctx, "agenziaentrate-gov-it/list-news-rss", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/agenziaentrate-gov-it/list-news-rss` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Max items to return (default 20).  |
| `query` | string |  | Optional case-insensitive substring filter on title or description.  |

## Details

This API retrieves items from the official Agenzia delle Entrate news and press releases RSS feed. It accepts optional parameters to filter feed items by keyword and set the maximum number of returned results.

### Use cases

- Tracking official tax agency press releases and portal announcements in real time.
- Filtering news items by specific tax topics or document types using keyword queries.
- Displaying an updated feed of Italian revenue agency communications inside an internal intranet or dashboard.
- Monitoring publication dates for newly released tax declaration drafts and guidelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/agenziaentrate-gov-it/list-news-rss" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Max items to return (default 20). |
| `query` | string | No | Optional case-insensitive substring filter on title or description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "feed": "news",
  "items": [
    {
      "description": null,
      "pub_date": "Mon, 21 Dec 2026 00:00:00 GMT",
      "title": "Interpello: Plusvalenza derivante dalla vendita, congiunta e contestuale, della nuda proprietà e dell'usufrutto di un terreno edificabile acquisito per donaz...",
      "url": "https://www.agenziaentrate.gov.it/portale/documents/20143/10506778/Risposta+n.+256_2026/6aa4313d-9a04-2d57-ef1c-302c85a125cb"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of news items included in the response. |
| `feed` | The identifier of the retrieved RSS feed channel, such as 'news'. |
| `items` | An array of individual news and announcement entries from the feed. |
| `items[].description` | The text summary or excerpt of the announcement, or null if not provided in the feed item. |
| `items[].pub_date` | The publication date and time formatted as an RFC 822 / GMT string (e.g., 'Mon, 21 Dec 2026 00:00:00 GMT'). |
| `items[].title` | The headline or title of the news entry or press release. |
| `items[].url` | The direct web address linking to the full document or article on agenziaentrate.gov.it. |

### Notes

- The 'limit' parameter defaults to 20 if omitted.
- The 'query' parameter executes a case-insensitive substring match across both the 'title' and 'description' fields.
- To inspect full web pages linked in the 'url' field, you can use [agenziaentrate-gov-it/get-page](get-page.md), or query official regulations directly using [agenziaentrate-gov-it/list-normativa-rss](list-normativa-rss.md).
- Data comes from Agenzia delle Entrate and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/agenziaentrate-gov-it/list-news-rss.json`](../../../catalog/models/agenziaentrate-gov-it/list-news-rss.json) · Store page: https://www.sandbase.ai/model/agenziaentrate-gov-it/list-news-rss
