# Priority Pass lounge directory, List Articles API: pricing, parameters and code examples

`prioritypass/list-articles` · data API · Priority Pass lounge directory, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/priority-pass-lounge-directory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prioritypass%2Flist-articles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover Priority Pass announcements and launches; feed slug into get_article.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prioritypass%2Flist-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prioritypass%2Flist-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prioritypass/list-articles", "kind": "newsroom"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prioritypass/list-articles', {'kind': 'newsroom'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prioritypass/list-articles", {
  "kind": "newsroom"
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
	result, err := c.Run(ctx, "prioritypass/list-articles", sandbase.Params{
		"kind": "newsroom",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prioritypass/list-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string | yes | Kind.  |
| `page` | number |  | 1-based page number; default 1. Use the continuation cursor for the next page.  |
| `locale` | string |  | Site locale prefix; default en-GB.  |

## Details

This endpoint returns a paginated list of Priority Pass newsroom articles or blog posts ordered from newest to oldest. Requests require specifying the publication kind (such as newsroom), with optional parameters for site locale and page number. Each article item includes metadata such as titles, publication dates, summaries, URLs, and slugs.

### Use cases

- Monitor official Priority Pass partnership announcements and lounge programme expansions.
- Retrieve article slugs to fetch complete content bodies using the get-article endpoint.
- Syndicate Priority Pass travel news and executive announcements into internal communication dashboards.
- Archive historical press releases and blog updates across different supported locales.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prioritypass/list-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"kind": "newsroom"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kind` | string | Yes | Kind. |
| `locale` | string | No | Site locale prefix; default en-GB. |
| `page` | number | No | 1-based page number; default 1. Use the continuation cursor for the next page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "articles": [
    {
      "description": "Priority Pass, the original and market-leading airport lounge and experiences programme, has announced the winners of the Pioneer of the Year and All Star of...",
      "id": "1uPp25h1GvZvjtkW3PAFPA",
      "image_url": "https://images.ctfassets.net/8xe045a85o8w/2AnJl3hXZ0qwLvRjt8xmjJ/b91ce8e09d084a69d838e08f92fbac83/PP_LoungeShoot_2024-.jpg",
      "published_date": "2026-09-30T00:00+01:00",
      "slug": "priority-pass-excellence-awards-2026-pioneer-all-star-winners",
      "title": "People and Innovation in Airport Experiences ",
      "type": "News",
      "url": "https://www.prioritypass.com/en-GB/newsroom/priority-pass-excellence-awards-2026-pioneer-all-star-winners"
    }
  ],
  "count": 5,
  "kind": "newsroom",
  "limit": 5,
  "locale": "en-GB",
  "next_page": 2,
  "observed_at_ms": 1798473129057,
  "page": 1,
  "source_url": "https://www.prioritypass.com/en-GB/newsroom",
  "total": 22
}
```

### Response fields

| Field | Meaning |
|---|---|
| `articles[]` | List of article summary objects returned for the requested page. |
| `articles[].id` | Unique alphanumeric identifier for the article entry. |
| `articles[].title` | Headline or title of the article. |
| `articles[].slug` | URL slug identifying the article, used as a key for detailed retrieval. |
| `articles[].published_date` | Publication date and time formatted as an ISO 8601 string with UTC offset. |
| `articles[].description` | Truncated plain-text summary or excerpt of the article body. |
| `articles[].image_url` | Direct URL pointing to the featured hero image. |
| `articles[].url` | Canonical web URL of the published article on the Priority Pass website. |
| `page` | Current 1-based page number returned in the response. |
| `next_page` | 1-based page number to request next, or null if no further pages exist. |

### Notes

- Results are paginated in batches of 5 items, using the 1-based `page` parameter and the `next_page` field to iterate.
- The default `locale` is `en-GB`, which formats URL paths and regional article selections.
- To retrieve full article text and extended metadata, pass the `articles[].slug` to [prioritypass/get-article](get-article.md).
- Data comes from Priority Pass lounge directory, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prioritypass/list-articles.json`](../../../catalog/models/prioritypass/list-articles.json) · Store page: https://www.sandbase.ai/model/prioritypass/list-articles
