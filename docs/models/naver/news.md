# Naver News Search API: pricing, parameters and code examples

`naver/news` · data API · Naver · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/naver.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=naver%2Fnews#inspect)

**Price:** variable (reference: $0.0008) · **Modes:** sync

Search Naver News by keyword to retrieve matching articles with headlines, snippets, media outlets, and release timestamps.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0008**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=naver%2Fnews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=naver%2Fnews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "naver/news", "query": "삼성전자"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('naver/news', {'query': '삼성전자'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("naver/news", {
  "query": "삼성전자"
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
	result, err := c.Run(ctx, "naver/news", sandbase.Params{
		"query": "삼성전자",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/naver/news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | integer |  | Which page of 10 articles to return, from 1 to 40. Each page is billed as one request. default `1`; range 1–40 |
| `sort` | string |  | Order of the articles: relevance, Naver's own ranking, the only one a source offers. one of: `relevance`; default `"relevance"` |
| `query` | string | yes | The Naver News search query, usually in Korean, e.g. 삼성전자.  |

## Details

This endpoint returns news articles from Naver News matching a specific query string. Each item includes the article title, original URL, text snippet, thumbnail link, and media source. Requests accept pagination controls to inspect up to 40 pages of results.

### Use cases

- Track Korean media coverage and press mentions for specific public companies.
- Aggregate regional news stories related to market trends or policy changes.
- Extract news article links and excerpts for natural language processing pipelines.
- Monitor brand sentiment and media mentions across South Korean news outlets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/naver/news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"page": 1, "query": "삼성전자"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | The Naver News search query, usually in Korean, e.g. 삼성전자. |
| `page` | integer | No | Which page of 10 articles to return, from 1 to 40. Each page is billed as one request. |
| `sort` | string | No | Order of the articles: relevance, Naver's own ranking, the only one a source offers. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "items": [
      {
        "createdUtc": 1798502400,
        "image": "https://search.pstatic.net/common/?src=https%3A%2F%2Fimgnews.pstatic.net%2Fimage%2Forigin%2F008%2F2026%2F12%2F29%2F5461226.jpg&type=fface200_200&expire=2&ref...",
        "position": 1,
        "snippet": "삼성전자가 내년 1월6일부터 9일(현지시간)까지 미국 라스베이거스에서 열리는 IT(정보기술)·가전 전시회 'CES 2027'에 C랩 전시관을 마련하고 C랩을 통해 육성한 스타트업의 글로벌 시장 진출을 지원한다고 29일 밝혔다. 이번 C랩 전시관에 참가하는 기업은 총 15개로 △삼성...",
        "source": "머니투데이",
        "title": "옷안에 무릎 로봇 '계단도 척척'…삼성전자, 스타트업과 CES 출격",
        "url": "https://www.mt.co.kr/industry/2026/12/29/2026122908503883326"
      }
    ],
    "query": "삼성전자"
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Boolean flag indicating whether the search returned any articles. |
| `data.query` | The search query submitted in the request. |
| `data.items[].title` | Headline of the news article. |
| `data.items[].snippet` | Brief summary or preview text from the article. |
| `data.items[].source` | Name of the news organization or media outlet. |
| `data.items[].url` | Direct link to the full story on the original news site. |
| `data.items[].image` | URL of the thumbnail image associated with the article. |
| `data.items[].createdUtc` | Timestamp marking when the article appeared, in Unix epoch seconds. |
| `data.items[].position` | Rank position of the article on the current page of results. |

### Notes

- Queries are typically submitted in Korean text to match regional news coverage.
- Pagination proceeds in fixed sets of 10 items, supporting page values from 1 to 40.
- The sort parameter supports relevance ordering.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0008 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/naver/news.json`](../../../catalog/models/naver/news.json) · Store page: https://www.sandbase.ai/model/naver/news
