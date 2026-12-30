# NFL.com News API: pricing, parameters and code examples

`nfl/news` · data API · NFL.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nfl-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nfl%2Fnews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull recent NFL.com news articles, web links, and summaries. Filter by content or team tag slug and paginate results with limit and cursor parameters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nfl%2Fnews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nfl%2Fnews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nfl/news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nfl/news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nfl/news", {});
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
	result, err := c.Run(ctx, "nfl/news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nfl/news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tag` | string |  | Content tag slug, e.g. atlanta-falcons (club slugs equal the lowercase hyphenated club name). Pattern: ^[A-Za-z0-9-]+$.  |
| `limit` | number |  | Articles per page, 1-50 (default 20).  |
| `cursor` | string |  | `next_cursor` from a previous page.  |

## Details

Returns recent news articles published on NFL.com, sorted newest first. Requests accept an optional content tag slug, such as a hyphenated team name, along with page size and cursor parameters.

### Use cases

- Displaying a live feed of official NFL news and editorial articles on a sports dashboard.
- Fetching team-specific articles such as local reports or injury updates by filtering with a club slug.
- Ingesting fantasy football waiver wire recommendations and transaction roundups.
- Archiving published article summaries, direct web links, and thumbnail assets for sports media monitoring.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nfl/news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from a previous page. |
| `limit` | number | No | Articles per page, 1-50 (default 20). |
| `tag` | string | No | Content tag slug, e.g. atlanta-falcons (club slugs equal the lowercase hyphenated club name). Pattern: ^[A-Za-z0-9-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "articles": [
    {
      "author": null,
      "description": "Which players should you scoop up to give your fantasy team a boost heading into the championship round in Week 17? Matt Okada spotlights the best waiver-wir...",
      "display_title": "Fantasy waiver wire: Top 15 targets for championship week headlined by red-hot RB",
      "id": "3cfc8697-fcee-4224-a302-151f9afabde1",
      "last_updated": "2026-12-28T16:33:39.376Z",
      "publish_date": "2026-12-28T16:22:42.056Z",
      "slug": "2026-nfl-fantasy-football-waiver-wire-week-17-rb-audric-estime-headlines-top-15-targets",
      "source": "League",
      "summary": "Sixteen Sundays of fantasy football are in the books. Time for the Week 17 waiver wire -- with fantasy championships hanging in the balance!\nSeveral of the n...",
      "tags": [
        {
          "slug": "waiver-wire-news",
          "team_id": null,
          "title": "Waiver Wire"
        }
      ],
      "thumbnail_url": "https://static.www.nfl.com/image/upload/t_q-best/league/ccwnffnpiyvxzvjwrdk5",
      "title": "2026 NFL fantasy football waiver wire, Week 17: RB Audric Estimé headlines top 15 targets",
      "type": "article",
      "web_url": "https://www.nfl.com/news/2026-nfl-fantasy-football-waiver-wire-week-17-rb-audric-estime-headlines-top-15-targets"
    }
  ],
  "count": 20,
  "country": "US",
  "generated_at": "2026-12-28T16:36:28.105Z",
  "language": "en",
  "next_cursor": "eyJhbGciOiJIUzI1NiJ9.eyJsaW1pdCI6IjIwIiwib2Zmc2V0IjoyMCwicXVlcnkiOnsibGltaXQiOiIyMCJ9fQ.kNkeP0agvjZ1oEr2jqAZZzPOhTOQ6le1jj4HBCGhNS0",
  "observed_at_ms": 1798475788206,
  "source_url": "https://www.nfl.com/news/",
  "tag": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `articles[].id` | Unique UUID identifying the news article. |
| `articles[].title` | Full headline of the published article. |
| `articles[].publish_date` | ISO 8601 timestamp representing when the article was originally published. |
| `articles[].summary` | Lead text or opening excerpt of the article body. |
| `articles[].web_url` | Canonical web URL to read the full article on NFL.com. |
| `articles[].tags[].slug` | Identifier slug for a content category or team tag associated with the article. |
| `articles[].thumbnail_url` | Full URL pointing to the article's lead thumbnail image. |
| `count` | Number of articles returned in the current response page. |
| `next_cursor` | Opaque base64 string passed to the `cursor` parameter to retrieve the next page of articles. |

### Notes

- Pagination is handled via `next_cursor`, which should be supplied to the `cursor` parameter on subsequent requests.
- The `limit` parameter accepts values from 1 to 50, defaulting to 20 articles per page.
- The `tag` parameter expects lowercase alphanumeric hyphenated slugs, matching club names like `atlanta-falcons` or category tags like `fantasy-news`.
- To access structured player health updates instead of editorial stories, use [nfl/injury-report](injury-report.md).
- Data comes from NFL.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nfl/news.json`](../../../catalog/models/nfl/news.json) · Store page: https://www.sandbase.ai/model/nfl/news
