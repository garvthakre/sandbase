# Aistockmap Get Company News API: pricing, parameters and code examples

`aistockmap/get-company-news` · data API · Aistockmap · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aistockmap.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aistockmap%2Fget-company-news#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for headlines about a company.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Fget-company-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Fget-company-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aistockmap/get-company-news", "code": "2330"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aistockmap/get-company-news', {'code': '2330'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aistockmap/get-company-news", {
  "code": "2330"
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
	result, err := c.Run(ctx, "aistockmap/get-company-news", sandbase.Params{
		"code": "2330",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aistockmap/get-company-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string | yes | Stock code as Aistockmap uses it: TW 4-6 digit code (2330, 00400A), US ticker (NVDA), JP {code}.JP, KR {code}.KS. Case-insensitive; normalized to upper case. Pattern: ^[A-Za-z0-9][A-Za-z0-9.\-]{0,11}$.  |

## Details

This API returns recent news headlines aggregated for a specific company, including article titles, publisher sources, publication timestamps, and direct URLs. It requires a single stock identifier covering Taiwan, US, Japan, or South Korea markets.

### Use cases

- Displaying a feed of current news articles on a company profile page.
- Monitoring breaking headlines following unusual stock volume or price movements.
- Auditing media coverage frequency and publisher sources for an equity portfolio.
- Extracting external article links for automated sentiment analysis and archiving.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aistockmap/get-company-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "2330"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | Stock code as Aistockmap uses it: TW 4-6 digit code (2330, 00400A), US ticker (NVDA), JP {code}.JP, KR {code}.KS. Case-insensitive; normalized to upper case. Pattern: ^[A-Za-z0-9][A-Za-z0-9.\-]{0,11}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "code": "2330",
  "count": 11,
  "items": [
    {
      "link": "https://tw.stock.yahoo.com/news/%E5%8F%B0%E7%A9%8D%E9%9B%BB%E9%80%A3%E5%81%87%E5%BE%8C%E7%84%A1%E6%9C%9B%E7%B4%85%E7%9B%A4%EF%BC%81%E5%B7%9D%E6%99%AE%E4%B8%8...",
      "published_at": "Sun, 27 Dec 2026 16:00:00 GMT",
      "source": "tw.stock.yahoo.com",
      "title": "台積電連假後無望紅盤！川普一句警告跌破2100元 分析師：站上 2145元才算轉強"
    }
  ],
  "observed_at_ms": 1798474692531,
  "url": "https://aistockmap.com/api/news?stockId=2330"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | Stock code associated with the news articles, normalized to uppercase. |
| `count` | Total number of news article items returned in the response. |
| `items` | List of recent news stories matched to the stock code. |
| `items[].link` | Direct URL linking to the external news article. |
| `items[].published_at` | Article publication timestamp formatted as an RFC 2822 string in GMT. |
| `items[].source` | Domain name of the news publisher or media outlet. |
| `items[].title` | Full headline text of the news article. |
| `observed_at_ms` | Epoch timestamp in milliseconds when the records were aggregated. |

### Notes

- Accepts 4 to 6 digit Taiwan codes (such as 2330), US tickers (NVDA), Japanese codes ({code}.JP), and Korean codes ({code}.KS). Inputs are case-insensitive.
- An invalid or unrecognized stock code returns a not_found error, while a known stock with no recent articles returns an empty items list.
- To look up valid stock symbols, use [aistockmap/search-companies](search-companies.md) or [aistockmap/get-company](get-company.md).
- Data comes from Aistockmap and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aistockmap/get-company-news.json`](../../../catalog/models/aistockmap/get-company-news.json) · Store page: https://www.sandbase.ai/model/aistockmap/get-company-news
