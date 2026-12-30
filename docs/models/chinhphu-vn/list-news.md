# Vietnam Government Portal (Chinhphu.vn) List News API: pricing, parameters and code examples

`chinhphu-vn/list-news` · data API · Vietnam Government Portal (Chinhphu.vn) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vietnam-government-portal-chinhphu-vn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=chinhphu-vn%2Flist-news#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

List English news articles from the Vietnam Government Portal. Filter policy changes and central announcements by keyword query, section, and limit.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=chinhphu-vn%2Flist-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=chinhphu-vn%2Flist-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "chinhphu-vn/list-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('chinhphu-vn/list-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("chinhphu-vn/list-news", {});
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
	result, err := c.Run(ctx, "chinhphu-vn/list-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/chinhphu-vn/list-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum articles to return (default 20, max 50); more than 24 reads further timeline pages.  |
| `query` | string |  | Optional keywords, searched with the site's own full-archive search within the section (newest first). Case-insensitive; Vietnamese diacritics are removed before searching because English article titles spell names…  |
| `section` | string |  | News section (default 'economy'). business is the site's Business news archive, whose newest articles date from 2021.  |

## Details

This API retrieves official English-language news articles published on the Vietnam Government Portal (en.baochinhphu.vn), ordered from newest to oldest. It accepts optional parameters to filter by portal section, execute keyword searches across the section's archive, and limit the number of returned articles.

### Use cases

- Monitor official statements and national policy developments in English covering Vietnam's economy and politics.
- Track energy infrastructure announcements and public investment approvals published by the central government.
- Search historical government press releases for specific regional development initiatives like Phu Quoc.
- Ingest standardized summaries and source URLs for macroeconomic updates issued by the Prime Minister.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/chinhphu-vn/list-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum articles to return (default 20, max 50); more than 24 reads further timeline pages. |
| `query` | string | No | Optional keywords, searched with the site's own full-archive search within the section (newest first). Case-insensitive; Vietnamese diacritics are removed before searching because English article titles spell names without them (Phú Quốc is searched as phu quoc). An empty list means the site has no matching article in that section; try another section. |
| `section` | string | No | News section (default 'economy'). business is the site's Business news archive, whose newest articles date from 2021. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "has_more": true,
  "items": [
    {
      "published_at": "2026-12-25T12:50:00+07:00",
      "summary": "VGP - The Government has approved a list of 36 urgent power grid projects for the period 2026-2030 with a preliminary total investment of about VND132,808.5 ...",
      "title": "Gov’t approves 36 urgent power grid projects",
      "url": "https://en.baochinhphu.vn/govt-approves-36-urgent-power-grid-projects-111261225145828309.htm"
    }
  ],
  "query": null,
  "section": "economy",
  "source_url": "https://en.baochinhphu.vn/economy.htm"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of article items returned in the current response. |
| `has_more` | Boolean indicator showing if additional articles can be fetched beyond the current list. |
| `items[]` | List of news article objects matching the specified section and search criteria. |
| `items[].published_at` | The publication date and time of the article in ISO 8601 format with timezone offset. |
| `items[].summary` | A brief introductory text snippet summarizing the news article. |
| `items[].title` | The full headline of the news article. |
| `items[].url` | The absolute URL pointing to the full article on the Vietnam Government Portal. |
| `query` | The search keyword string applied to the request, or null if no search term was specified. |
| `section` | The news section code targeted by the query, such as 'economy'. |
| `source_url` | The direct web address of the portal page corresponding to the query and section. |

### Notes

- The limit parameter defaults to 20 with a maximum of 50; values above 24 cause the API to paginate deeper into the portal timeline.
- Search queries are case-insensitive and have Vietnamese diacritics stripped automatically (for example, 'Phú Quốc' resolves as 'phu quoc').
- An empty items array indicates no matching articles were found within that specific section; searching a different section may yield results.
- For regulatory texts rather than general news, use [chinhphu-vn/list-legal-documents](list-legal-documents.md) or retrieve specific statutes via [chinhphu-vn/get-legal-document](get-legal-document.md).
- Data comes from Vietnam Government Portal (Chinhphu.vn) and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/chinhphu-vn/list-news.json`](../../../catalog/models/chinhphu-vn/list-news.json) · Store page: https://www.sandbase.ai/model/chinhphu-vn/list-news
