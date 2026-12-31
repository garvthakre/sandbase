# Poland Tax Portal News Announcements API: pricing, parameters and code examples

`podatki-gov-pl/list-news` · data API · Poland Tax Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/poland-tax-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=podatki-gov-pl%2Flist-news#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

List official Polish tax portal announcements and legal changes. Search notices by keyword query with limit, page, and continuation cursor parameters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=podatki-gov-pl%2Flist-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=podatki-gov-pl%2Flist-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "podatki-gov-pl/list-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('podatki-gov-pl/list-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("podatki-gov-pl/list-news", {});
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
	result, err := c.Run(ctx, "podatki-gov-pl/list-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/podatki-gov-pl/list-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of `limit` items (default 1).  |
| `limit` | number |  | Items per page, 1 to 50 (default 20); the site serves exactly this page size.  |
| `query` | string |  | Search podatki.gov.pl's whole news archive with the site's own search (titles and article text, case-insensitive). It matches whole words, Polish inflection is not normalised ('walut' and 'waluty' differ), and with…  |
| `continuation` | string |  | Cursor from the previous call's continuation ("<page>:<limit>"); repeat the same query.  |

## Details

This API lists and searches official tax announcements, legal updates, and technical notices published on the Polish Ministry of Finance portal (podatki.gov.pl), ordered newest first. It accepts optional full-text search terms as well as pagination controls such as page number, limit, or a continuation cursor.

### Use cases

- Monitoring regulatory announcements and deployment schedules for the National e-Invoicing System (KSeF).
- Tracking official notices regarding changes to Polish VAT, PIT, and CIT tax rules.
- Alerting teams to maintenance windows and service notices for the e-Urząd Skarbowy portal.
- Collecting article URLs to fetch complete publication texts using [podatki-gov-pl/get-article](get-article.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/podatki-gov-pl/list-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Cursor from the previous call's continuation ("<page>:<limit>"); repeat the same query. |
| `limit` | number | No | Items per page, 1 to 50 (default 20); the site serves exactly this page size. |
| `page` | number | No | 1-based page of `limit` items (default 1). |
| `query` | string | No | Search podatki.gov.pl's whole news archive with the site's own search (titles and article text, case-insensitive). It matches whole words, Polish inflection is not normalised ('walut' and 'waluty' differ), and with several words an item matching any of them is returned. Needs at least one word of 2+ characters. Example: "walut". |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "categories": [
        "Ogłoszenia i wiadomości"
      ],
      "published_date": "23.12.2026",
      "title": "Nowe wzory zawiadomień GLB-Z1, GLB-Z2 i GLB-Z3 w zakresie opodatkowania wyrównawczego",
      "url": "https://www.podatki.gov.pl/aktualnosci/nowe-wzory-zawiadomien-glb-z1-glb-z2-i-glb-z3-w-zakresie-opodatkowania-wyrownawczego"
    }
  ],
  "page": 1,
  "total": 342
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of news items returned in the current page. |
| `page` | The current 1-based page number. |
| `total` | The total number of news items matching the query across all pages. |
| `items[].title` | The headline of the tax announcement or article. |
| `items[].url` | The direct web address to the article on podatki.gov.pl. |
| `items[].published_date` | The publication date of the announcement, formatted as DD.MM.YYYY. |
| `items[].categories[]` | Category tags assigned to the article, such as announcement or notice classifications. |

### Notes

- The `query` parameter matches full words without Polish grammatical inflection normalization; queries with multiple words return articles matching any of the words.
- Queries must contain at least one word with two or more characters.
- Pagination supports a `limit` between 1 and 50 items (default 20), accessed via `page` or by passing the `continuation` string from the previous response.
- Full content for an article can be retrieved by passing its `url` to [podatki-gov-pl/get-article](get-article.md).
- Data comes from Poland Tax Portal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/podatki-gov-pl/list-news.json`](../../../catalog/models/podatki-gov-pl/list-news.json) · Store page: https://www.sandbase.ai/model/podatki-gov-pl/list-news
