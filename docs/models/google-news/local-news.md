# Google News Local Stories API: pricing, parameters and code examples

`google-news/local-news` · data API · Google News · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/google-news.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=google-news%2Flocal-news#inspect)

**Price:** $0.024 per run in this example (actual price may vary) · **Modes:** sync

List local news stories from Google News for a specific city, state, or region. It takes a location name along with optional country and language edition codes.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.024 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.024)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=google-news%2Flocal-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=google-news%2Flocal-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "google-news/local-news", "location": "London"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('google-news/local-news', {'location': 'London'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("google-news/local-news", {
  "location": "London"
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
	result, err := c.Run(ctx, "google-news/local-news", sandbase.Params{
		"location": "London",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/google-news/local-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `country` | string |  | Two-letter code of the edition, such as us, gb or jp, from editions. Default us. Pairs not listed are rejected before any charge. Supported countries: US, GB, CN, HK, TW, JP, KR, SG, DE, FR, ES, IT, NL, RU, BR, PT, MX,…  |
| `language` | string |  | Language of the edition, such as en, ja or zh-TW, paired with the country as in editions. Left out, the country's first language is used.  |
| `location` | string | yes | A city, state or region name such as London, up to 100 characters.  |
| `page_token` | string |  | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call, and the last page has no…  |

## Details

This endpoint returns localized Google News articles for a target city, state, or geographic area. It requires a location string and accepts optional country and language edition codes. Responses provide article headlines, redirect links, reporting outlets, release timestamps in UTC, and counts of related coverage.

### Use cases

- Monitor municipal breaking news and current events for specific cities.
- Track regional press coverage for targeted organizations or public figures.
- Aggregate local news feeds into location-based information portals.
- Analyze reporting trends across different state or regional media markets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/google-news/local-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"location": "London"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `location` | string | Yes | A city, state or region name such as London, up to 100 characters. |
| `country` | string | No | Two-letter code of the edition, such as us, gb or jp, from editions. Default us. Pairs not listed are rejected before any charge. Supported countries: US, GB, CN, HK, TW, JP, KR, SG, DE, FR, ES, IT, NL, RU, BR, PT, MX, AR, CL, CO, CA, AU, NZ, IN, ID, MY, TH, VN, PH, TR, PL, SE, NO, CH, AT, BE, IE, SA, AE, EG, IL, ZA, NG, UA, CZ, GR, RO. |
| `language` | string | No | Language of the edition, such as en, ja or zh-TW, paired with the country as in editions. Left out, the country's first language is used. |
| `page_token` | string | No | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call, and the last page has no next_page_token. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "local_news",
  "count": 20,
  "next_page_token": "pt1.lqKlhvjNixT0PKwhsoH5en3sepN8_SKGhQ8ojmwgtldE25dHYQU1YBv14r45wjximc_yVoLYLfLp2nVedJnfoESApa2ZVd6G3FpIy7IXFvEa0WZ3lxJKg2qbhWHSih2v1Bv-WMNArTrNExV5oFDA44Ftd...",
  "pagination": {
    "has_more": true,
    "page": 1,
    "stop_reason": null
  },
  "platform": "google_news",
  "results": [
    {
      "country_code": "US",
      "id": "CBMitAFBVV95cUxNLVBZRDYxMDg4VDhfUzlLZWFURGtXeThsMEZ0MjBiNEE0aGMyd3BlTlBYcFVQTndBZjF0REZpa1JITHRqdHBXOW1xVk9CWnJBR2FuTVo5V2g1cXRNSHFtSUhFbU81cHg5eElGVVNJeG1xd...",
      "language": "en-US",
      "platform": "google_news",
      "published_at": "2026-12-27T12:25:11+00:00",
      "rank": 1,
      "related_count": 0,
      "source": "London Evening Standard",
      "source_domain": "standard.co.uk",
      "source_url": "https://www.standard.co.uk",
      "title": "Lily Allen buys £3.5million Notting Hill home after success of award-winning album on marriage split",
      "total_count": 70,
      "url": "https://news.google.com/rss/articles/CBMitAFBVV95cUxNLVBZRDYxMDg4VDhfUzlLZWFURGtXeThsMEZ0MjBiNEE0aGMyd3BlTlBYcFVQTndBZjF0REZpa1JITHRqdHBXOW1xVk9CWnJBR2FuTVo5..."
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].title` | Headline of the news article. |
| `results[].url` | Google News link that redirects to the full article. |
| `results[].source` | Name of the news organization reporting the story. |
| `results[].source_domain` | Domain name of the reporting news organization. |
| `results[].published_at` | UTC date and time when the article became available. |
| `results[].related_count` | Total number of other news items covering the same story. |
| `results[].total_count` | Total count of stories available in the regional feed. |
| `next_page_token` | Token passed as page_token to fetch the next set of results. |

### Notes

- Results return up to 20 articles per page, with approximately 70 articles available per feed.
- Pagination requires passing next_page_token into the page_token parameter with all other query parameters unchanged.
- The country and language parameters must match a valid supported edition pair; country defaults to us.

### Pricing

$0.024 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/google-news/local-news.json`](../../../catalog/models/google-news/local-news.json) · Store page: https://www.sandbase.ai/model/google-news/local-news
