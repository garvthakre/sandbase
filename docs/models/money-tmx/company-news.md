# TMX Money Company News API: pricing, parameters and code examples

`money-tmx/company-news` · data API · TMX Money · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tmx-money.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=money-tmx%2Fcompany-news#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need the recent announcements of a TSX/TSXV company or the id of an article to read in full.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Fcompany-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Fcompany-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "money-tmx/company-news", "symbol": "SHOP"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('money-tmx/company-news', {'symbol': 'SHOP'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("money-tmx/company-news", {
  "symbol": "SHOP"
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
	result, err := c.Run(ctx, "money-tmx/company-news", sandbase.Params{
		"symbol": "SHOP",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/money-tmx/company-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `limit` | number |  | Items per page.  |
| `locale` | string |  | Locale.  |
| `symbol` | string | yes | Symbol as shown on money.tmx.com: TSX/TSXV ticker (SHOP, RY, BAM.A), `:US` for a US listing (SHOP:US), `^` for an index (^TSX), `$` for FX ($CADUSD). Pattern: ^[A-Za-z0-9.^$/:-]{1,24}$.  |

## Details

Returns paginated news articles and press releases associated with a specific TMX financial symbol, ordered with the newest items first. It requires a valid symbol string such as a TSX/TSXV ticker, index, or currency pair, with optional pagination parameters.

### Use cases

- Displaying a recent corporate announcements feed on an equity quote page.
- Retrieving unique article identifiers to fetch complete text via the [money-tmx/news-article](news-article.md) endpoint.
- Tracking market press releases for Canadian-listed companies.
- Monitoring major corporate updates and index-related news over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/money-tmx/company-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "SHOP"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Items per page. |
| `locale` | string | No | Locale. |
| `page` | number | No | Page. |
| `symbol` | string | Yes | Symbol as shown on money.tmx.com: TSX/TSXV ticker (SHOP, RY, BAM.A), `:US` for a US listing (SHOP:US), `^` for an index (^TSX), `$` for FX ($CADUSD). Pattern: ^[A-Za-z0-9.^$/:-]{1,24}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "datetime": "2026-12-07T09:05:00-05:00",
      "headline": "U.S. Shoppers Spent a Record $15.6 Billion Online on Cyber Monday",
      "news_id": "8723654547962496",
      "source": "Canada Newswire via QuoteMedia",
      "summary": "U.S. Shoppers Spent a Record $15.6 Billion Online on Cyber Monday Canada NewsWire ..."
    }
  ],
  "limit": 10,
  "next_page": 2,
  "observed_at_ms": 1798477667971,
  "page": 1,
  "source_url": "https://money.tmx.com/en/quote/SHOP/news",
  "symbol": "SHOP"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of news items returned in the current response page. |
| `items[].datetime` | The publication date and time of the article in ISO 8601 format with timezone offset. |
| `items[].headline` | The main headline or title of the news article or press release. |
| `items[].news_id` | The unique identifier string used to retrieve the full article content. |
| `items[].source` | The originating news wire service or publisher attribution. |
| `items[].summary` | A short excerpt or snippet of the article body text. |
| `next_page` | The integer number of the next page, provided when additional items are available. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the data was retrieved. |
| `symbol` | The symbol ticker that was queried. |

### Notes

- Symbols follow money.tmx.com conventions: standard TSX/TSXV tickers (e.g., SHOP, RY), US listings with a `:US` suffix (SHOP:US), indices prefixed with `^` (^TSX), and currency pairs with `$` ($CADUSD).
- Pagination is handled via `page` and `limit`; `next_page` is set when the current page is full.
- An unknown symbol returns `not_found`, while a valid symbol with no associated news returns an empty `items` array.
- Pass `items[].news_id` to [money-tmx/news-article](news-article.md) to retrieve the complete text of an article.
- Data comes from TMX Money and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/money-tmx/company-news.json`](../../../catalog/models/money-tmx/company-news.json) · Store page: https://www.sandbase.ai/model/money-tmx/company-news
