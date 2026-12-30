# TMX Money News Article API: pricing, parameters and code examples

`money-tmx/news-article` · data API · TMX Money · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tmx-money.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=money-tmx%2Fnews-article#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a `news_id` from `company_news` and need the article text.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Fnews-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Fnews-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "money-tmx/news-article", "news_id": "4883675477075330"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('money-tmx/news-article', {'news_id': '4883675477075330'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("money-tmx/news-article", {
  "news_id": "4883675477075330"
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
	result, err := c.Run(ctx, "money-tmx/news-article", sandbase.Params{
		"news_id": "4883675477075330",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/money-tmx/news-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `news_id` | string | yes | Numeric story id from `company_news`. Pattern: ^[0-9]{1,20}$.  |
| `max_chars` | number |  | Maximum characters of `story_text` returned.  |

## Details

This API retrieves the full text and metadata for a single financial news story using its unique identifier. It returns the headline, publication timestamp, publishing wire source, summary, optional thumbnail URL, and plain-text body with HTML tags removed and entities decoded. Requests require a numeric `news_id` and accept an optional `max_chars` parameter to truncate the story length.

### Use cases

- Displaying complete article content and cover images inside an investment research portal.
- Ingesting raw corporate announcement texts for sentiment analysis and NLP pipelines.
- Extracting executive statements and financial metrics from full earnings press releases.
- Archiving plain-text news stories tied to specific corporate events.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/money-tmx/news-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"news_id": "4883675477075330"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Maximum characters of `story_text` returned. |
| `news_id` | string | Yes | Numeric story id from `company_news`. Pattern: ^[0-9]{1,20}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "datetime": "2026-08-05T07:00:00-04:00",
  "headline": "Shopify Delivers Big: 30%+ Growth Across GMV, Revenue, Gross Profit, and Free Cash Flow",
  "news_id": "4883675477075330",
  "observed_at_ms": 1798477677948,
  "source": "GlobeNewswire via QuoteMedia",
  "story_chars": 15768,
  "story_text": "Shopify Delivers Big: 30%+ Growth Across GMV, Revenue, Gross Profit, and Free Cash Flow\n\nInternet, Everywhere, Aug. 05, 2026 (GLOBE NEWSWIRE) -- Shopify (NAS...",
  "story_truncated": false,
  "summary": "Internet, Everywhere, Aug. 05, 2026 (GLOBE NEWSWIRE) -- Shopify (NASDAQ, TSX: SHOP) announced today financial results for the quarter ended June 30, 2026. Sh...",
  "thumbnail_url": "https://ml.globenewswire.com/media/28cdf29b-fa48-43e3-a710-ea3ab811a26c/small/shopify-logo-black-png.png"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `news_id` | The unique numeric identifier of the news story. |
| `headline` | The article headline as plain text. |
| `datetime` | The publication date and time in ISO 8601 format with timezone offset. |
| `source` | The wire service or news agency that distributed the story. |
| `summary` | A brief introductory summary or excerpt of the article. |
| `story_text` | The complete article body text with all HTML tags stripped and entities decoded. |
| `story_chars` | The total number of characters in the full article text. |
| `story_truncated` | Boolean indicating whether the story text was cut off by the `max_chars` parameter limit. |
| `thumbnail_url` | The direct URL to the image associated with the article. |
| `observed_at_ms` | Unix timestamp in milliseconds when the article was recorded. |

### Notes

- You can retrieve valid `news_id` values by querying [money-tmx/company-news](company-news.md).
- The `news_id` parameter must be a numeric string up to 20 digits; an unrecognized ID returns a `not_found` response.
- Set `max_chars` to constrain the payload size of `story_text`; check `story_truncated` to see if the content was shortened.
- Data comes from TMX Money and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/money-tmx/news-article.json`](../../../catalog/models/money-tmx/news-article.json) · Store page: https://www.sandbase.ai/model/money-tmx/news-article
