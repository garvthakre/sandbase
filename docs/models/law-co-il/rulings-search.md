# law.co.il Rulings Search API: pricing, parameters and code examples

`law-co-il/rulings-search` · data API · law.co.il · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/law-co-il.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=law-co-il%2Frulings-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find rulings or coverage by keyword, party name or subject in Hebrew (the rulings archive is Hebrew-only; English terms match where they appear in the text).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=law-co-il%2Frulings-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=law-co-il%2Frulings-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "law-co-il/rulings-search", "query": "ספאם"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('law-co-il/rulings-search', {'query': 'ספאם'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("law-co-il/rulings-search", {
  "query": "ספאם"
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
	result, err := c.Run(ctx, "law-co-il/rulings-search", sandbase.Params{
		"query": "ספאם",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/law-co-il/rulings-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based results page (8 cards per page). Pass next_page from the previous response.  |
| `query` | string | yes | Search text (Hebrew or English).  |
| `topic` | string |  | Topic slug (e.g. spam-email, privacy-security, copyright). Requires a specific section; the site ignores topic filters for `all`. Pattern: ^[a-z0-9-]+$.  |
| `section` | string |  | Restrict to one section; `all` searches every section. computer-law is the court rulings archive.  |
| `time_frame` | string |  | Time frame.  |

## Details

This API performs full-text search across law.co.il editorial summaries, court rulings, news, articles, and legislation covering Israeli cyber, privacy, and IP law. It requires a text query and accepts optional filters for site section, topic slug, and time frame. Results are returned as paginated cards containing document snippets, case metadata, and canonical URLs.

### Use cases

- Search Israeli legal summaries for specific keywords such as copyright infringement or spam violations.
- Locate cyber and privacy court rulings by searching for specific litigant names or case numbers.
- Monitor Israeli legal commentary and news articles related to new digital regulations or foreign statutes.
- Retrieve preliminary search hits before fetching complete judgment summaries and PDF links via the item details endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/law-co-il/rulings-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "ספאם"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based results page (8 cards per page). Pass next_page from the previous response. |
| `query` | string | Yes | Search text (Hebrew or English). |
| `section` | string | No | Restrict to one section; `all` searches every section. computer-law is the court rulings archive. |
| `time_frame` | string | No | Time frame. |
| `topic` | string | No | Topic slug (e.g. spam-email, privacy-security, copyright). Requires a specific section; the site ignores topic filters for `all`. Pattern: ^[a-z0-9-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "case_number": "ת\"ק 82659-12-25",
      "path": "/computer-law/2026/12/21/rotem-v-the-open-university/",
      "published_at": "2026-12-21T14:41:22+02:00",
      "reading_time": "2 דקות",
      "section": "computer-law",
      "slug": "rotem-v-the-open-university",
      "summary": "הודעות ששולח מוסד אקדמי אינן מוחרגות מ\"חוק הספאם\" (פסק-דין, תביעות קטנות כפ\"ס, הרשמת רעות זיו, 21.10.2026):\n\nהעובדות: התובע טען כי הנתבעת שלחה לו 8 הודעות דו...",
      "title": "ת\"ק 82659-12-25 רותם נ' האוניברסיטה הפתוחה - הלשכה המשפטית",
      "topic": {
        "name": "ספאם ודואל",
        "slug": "spam-email"
      },
      "url": "https://www.law.co.il/computer-law/2026/12/21/rotem-v-the-open-university/"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798473401318,
  "page": 1,
  "query": "ספאם",
  "section": "all",
  "source_url": "https://www.law.co.il/search/?q=%D7%A1%D7%A4%D7%90%D7%9D&search_in=all&time_frame=all&page=1",
  "time_frame": "all",
  "topic": null,
  "total_results": 1319
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].title` | The headline or legal case caption for the entry. |
| `items[].case_number` | The formal court case number, or null if the item is a news article or commentary. |
| `items[].path` | The absolute site path to the individual article or ruling summary. |
| `items[].published_at` | Publication timestamp in ISO 8601 format including timezone offset. |
| `items[].summary` | An excerpt of the editorial summary or case facts in Hebrew. |
| `items[].topic.slug` | The topic identifier slug corresponding to the entry classification. |
| `items[].url` | The full canonical URL of the article or judgment summary on law.co.il. |
| `next_page` | The page number to pass in the subsequent request to fetch the next set of results, or null if no further pages exist. |
| `total_results` | The total count of matching entries across the searched archive. |

### Notes

- Results return exactly 8 items per page; advance pages by passing the `next_page` integer into the `page` request parameter.
- Search queries execute as full-text substring searches against editorial text rather than structured party indices, meaning party queries return results only if named within the editorial text.
- The `topic` filter is valid only when targeting a specific `section`; topic filtering is ignored when `section` is set to `all`.
- Use the returned URL or path with [law-co-il/rulings-get-item](rulings-get-item.md) to access full case texts, detailed metadata, and official PDF attachments.
- Data comes from law.co.il and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/law-co-il/rulings-search.json`](../../../catalog/models/law-co-il/rulings-search.json) · Store page: https://www.sandbase.ai/model/law-co-il/rulings-search
