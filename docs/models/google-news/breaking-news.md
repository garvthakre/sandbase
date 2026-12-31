# Google News Breaking Timeline API: pricing, parameters and code examples

`google-news/breaking-news` · data API · Google News · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/google-news.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=google-news%2Fbreaking-news#inspect)

**Price:** $0.009584 per run in this example (actual price may vary) · **Modes:** sync

List breaking news articles across multiple topics combined into a single chronological feed. Filter results by edition country, language, time window, and category topics.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.009584 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.009584)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=google-news%2Fbreaking-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=google-news%2Fbreaking-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "google-news/breaking-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('google-news/breaking-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("google-news/breaking-news", {});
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
	result, err := c.Run(ctx, "google-news/breaking-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/google-news/breaking-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `hours` | integer |  | How many hours to look back, 1 to 168. Default 24.  |
| `topics` | string |  | One to four topic names separated by commas, such as world,business. Default world,business,technology.  |
| `country` | string |  | Two-letter code of the edition, such as us, gb or jp, from editions. Default us. Pairs not listed are rejected before any charge. Supported countries: US, GB, CN, HK, TW, JP, KR, SG, DE, FR, ES, IT, NL, RU, BR, PT, MX,…  |
| `language` | string |  | Language of the edition, such as en, ja or zh-TW, paired with the country as in editions. Left out, the country's first language is used.  |
| `page_token` | string |  | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call, and the last page has no…  |

## Details

This endpoint returns a consolidated timeline of recent news stories sorted newest first across up to four topics. It requires topic identifiers, country, and language parameters to select the edition, with an optional lookback window in hours. Responses include article headlines, source metadata, redirect URLs, and links to related coverage of the same event.

### Use cases

- Monitor breaking global headlines across business, technology, and world news in real time.
- Track related articles and coverage density for major ongoing news events.
- Aggregate localized national news feeds filtered by specific country and language editions.
- Build automated dashboards that display the latest news updates from the past 24 hours.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/google-news/breaking-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Two-letter code of the edition, such as us, gb or jp, from editions. Default us. Pairs not listed are rejected before any charge. Supported countries: US, GB, CN, HK, TW, JP, KR, SG, DE, FR, ES, IT, NL, RU, BR, PT, MX, AR, CL, CO, CA, AU, NZ, IN, ID, MY, TH, VN, PH, TR, PL, SE, NO, CH, AT, BE, IE, SA, AE, EG, IL, ZA, NG, UA, CZ, GR, RO. |
| `hours` | integer | No | How many hours to look back, 1 to 168. Default 24. |
| `language` | string | No | Language of the edition, such as en, ja or zh-TW, paired with the country as in editions. Left out, the country's first language is used. |
| `page_token` | string | No | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call, and the last page has no next_page_token. |
| `topics` | string | No | One to four topic names separated by commas, such as world,business. Default world,business,technology. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "breaking_news",
  "count": 20,
  "next_page_token": "pt1._bxyQHCHzE7sdMAev-LYhSEpQmyo6Rwri2m9b1yfgLM2QjypEjoctC6ZHrqzTsH5wYJ-gNeICTB845eCydKlyY21KYx5I3xwwU3DnZlCopqca3Zj-nIV1SAbLQ_8ZjK0agDiR5cyU3D99EEpzVcHFwtnW...",
  "pagination": {
    "has_more": true,
    "page": 1,
    "stop_reason": null
  },
  "platform": "google_news",
  "results": [
    {
      "country_code": "US",
      "id": "CBMitwFBVV95cUxOaHpSUGhxeXVpRWNvVzNPT0VXSl85am8tcFl6SlRwdmh1anNZU3Via2U0LTAxMFRuODM1akJGY1dKN2huQVUxV0tfcGRzMm4zRUNFUXJkNllHT0VIUVZCd3cxNjB5aDlWQVNEWXBTX0pte...",
      "language": "en-US",
      "platform": "google_news",
      "published_at": "2026-12-27T14:00:11+00:00",
      "rank": 1,
      "related_count": 0,
      "source": "Reuters",
      "source_domain": "reuters.com",
      "source_url": "https://www.reuters.com",
      "title": "Brazil retirement home fire kills at least 14 on Christmas Day",
      "total_count": 117,
      "url": "https://news.google.com/rss/articles/CBMitwFBVV95cUxOaHpSUGhxeXVpRWNvVzNPT0VXSl85am8tcFl6SlRwdmh1anNZU3Via2U0LTAxMFRuODM1akJGY1dKN2huQVUxV0tfcGRzMm4zRUNFUXJk..."
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of primary news articles returned in the current response page. |
| `next_page_token` | Token to supply as page_token in the subsequent request to fetch the next page of results. |
| `results[].id` | Unique identifier for the news article entry. |
| `results[].title` | Headline of the news article. |
| `results[].published_at` | UTC timestamp indicating when the article was published. |
| `results[].source` | Display name of the news publisher. |
| `results[].source_domain` | Root web domain of the publisher. |
| `results[].url` | Google News link that redirects to the full article on the original source site. |
| `results[].related_articles[].title` | Headline of an additional article covering the same story. |
| `results[].total_count` | Total count of articles found across the entire feed matching the selected parameters. |

### Notes

- The topics parameter accepts one to four comma-separated category names and defaults to world,business,technology.
- Country and language parameters must match valid edition pairs, defaulting to country code us.
- The hours parameter controls how far back to retrieve articles, accepting integers between 1 and 168.
- Pagination uses next_page_token passed as page_token with identical parameters; the final page omits next_page_token.

### Pricing

$0.009584 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/google-news/breaking-news.json`](../../../catalog/models/google-news/breaking-news.json) · Store page: https://www.sandbase.ai/model/google-news/breaking-news
