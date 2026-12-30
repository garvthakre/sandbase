# Canadian Patents Database Search Patents API: pricing, parameters and code examples

`brevets-patents-ic-gc-ca/search-patents` · data API · Canadian Patents Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/canadian-patents-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=brevets-patents-ic-gc-ca%2Fsearch-patents#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find patent numbers by keyword, title, inventor, applicant or owner name, IPC class, PCT or international publication number, or a date range; then call get_patent with a returned patent_number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=brevets-patents-ic-gc-ca%2Fsearch-patents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=brevets-patents-ic-gc-ca%2Fsearch-patents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "brevets-patents-ic-gc-ca/search-patents", "query": "field:(words)"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('brevets-patents-ic-gc-ca/search-patents', {'query': 'field:(words)'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("brevets-patents-ic-gc-ca/search-patents", {
  "query": "field:(words)"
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
	result, err := c.Run(ctx, "brevets-patents-ic-gc-ca/search-patents", sandbase.Params{
		"query": "field:(words)",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/brevets-patents-ic-gc-ca/search-patents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `field` | string |  | Restrict `query` to one bibliographic field (the CPD advanced-search field list). `intl-number` is the WO international publication number, `pct-number` the PCT filing number.  |
| `query` | string | yes | Search words, or a raw CPD query expression (`field:(words)`, AND/OR/NOT, `date-field:[YYYY-MM-DD TO YYYY-MM-DD]`). Combined with `field`, only plain words belong here.  |
| `cursor` | string |  | `next_cursor` from the previous page (the zero-based offset of the next hit). Keep every other input identical. Pattern: ^[0-9]{1,5}$.  |
| `to_date` | string |  | Inclusive range end, YYYY-MM-DD. Requires `date_type` and `from_date`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `language` | string |  | Interface language of the results (English or French titles and summary URLs). The query syntax is the same in both.  |
| `date_type` | string |  | Which date the `from_date`/`to_date` range applies to. Requires both dates.  |
| `from_date` | string |  | Inclusive range start, YYYY-MM-DD. Requires `date_type` and `to_date`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `page_size` | number |  | Hits per page (the site serves 10, 25, 50 and 100; any value up to 100 is accepted).  |
| `search_type` | string |  | CPD search mode. Default: `basic` for plain words, `advanced` as soon as `field` or a date range is given. Pass `advanced` or `boolean` yourself when `query` is already a fielded expression.  |

## Details

This API searches the Canadian Patents Database using free-text keywords, targeted bibliographic fields, or boolean query expressions. It returns a paginated list of matching patents including patent numbers, titles, match rankings, and summary URLs. To perform a search, provide at least a `query` string, optionally combined with field or date constraints.

### Use cases

- Find Canadian patent numbers matching specific keywords or phrases to look up details with [brevets-patents-ic-gc-ca/get-patent](get-patent.md).
- Search for patents assigned to a specific applicant or owned by a particular company.
- Monitor patent filings within a designated date range using `date_type`, `from_date`, and `to_date`.
- Identify patents classified under a specific International Patent Classification (IPC) code or PCT number.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/brevets-patents-ic-gc-ca/search-patents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "field:(words)"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from the previous page (the zero-based offset of the next hit). Keep every other input identical. Pattern: ^[0-9]{1,5}$. |
| `date_type` | string | No | Which date the `from_date`/`to_date` range applies to. Requires both dates. |
| `field` | string | No | Restrict `query` to one bibliographic field (the CPD advanced-search field list). `intl-number` is the WO international publication number, `pct-number` the PCT filing number. |
| `from_date` | string | No | Inclusive range start, YYYY-MM-DD. Requires `date_type` and `to_date`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `language` | string | No | Interface language of the results (English or French titles and summary URLs). The query syntax is the same in both. |
| `page_size` | number | No | Hits per page (the site serves 10, 25, 50 and 100; any value up to 100 is accepted). |
| `query` | string | Yes | Search words, or a raw CPD query expression (`field:(words)`, AND/OR/NOT, `date-field:[YYYY-MM-DD TO YYYY-MM-DD]`). Combined with `field`, only plain words belong here. |
| `search_type` | string | No | CPD search mode. Default: `basic` for plain words, `advanced` as soon as `field` or a date range is given. Pass `advanced` or `boolean` yourself when `query` is already a fielded expression. |
| `to_date` | string | No | Inclusive range end, YYYY-MM-DD. Requires `date_type` and `from_date`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "display_limit_exceeded": true,
  "language": "en",
  "next_cursor": "10",
  "observed_at_ms": 1798473409023,
  "offset": 0,
  "page_size": 10,
  "query": "field:(words)",
  "records_displayable": 5000,
  "records_total": 274885,
  "results": [
    {
      "patent_number": "2959893",
      "rank": 1,
      "score_percent": 100,
      "source_url": "https://brevets-patents.ic.gc.ca/opic-cipo/cpd/eng/patent/2959893/summary.html?query=field%3A%28words%29&type=basic_search",
      "title": "WORD-FORMING AND WORD-GUESSING GAME"
    }
  ],
  "results_url": "https://brevets-patents.ic.gc.ca/opic-cipo/cpd/eng/search/results.html?query=field%3A%28words%29&start=1&num=10&type=basic_search&newSearch=1",
  "search_message": "274,885 documents out of 2,654,776 matched your query. Your results list exceeds the 5,000 hit display limit.",
  "search_type": "basic_search"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records_total` | Total number of patent records matching the query in the database. |
| `records_displayable` | Maximum number of matching records that can be retrieved through pagination, capped at 5000. |
| `display_limit_exceeded` | Boolean flag indicating whether the total matching records exceeded the 5,000-record display cap. |
| `next_cursor` | String representing the zero-based offset to pass as `cursor` in the next request to fetch the following page. |
| `results[].patent_number` | Unique Canadian patent identifier for the matched document. |
| `results[].rank` | Position of the patent in the search results ordered by relevance score. |
| `results[].score_percent` | Relevance score of the patent relative to the query, expressed as an integer percentage. |
| `results[].title` | Invention title of the patent in the requested language. |
| `results[].source_url` | Web URL to the patent summary page on the official Canadian Patents Database website. |

### Notes

- Paginate through results by setting `cursor` to the `next_cursor` string returned by the previous page while keeping all other query parameters unchanged.
- The underlying database allows displaying at most 5,000 results per query (`records_displayable`); broad queries should be narrowed using `field` or date ranges (`from_date`, `to_date`, and `date_type`).
- Date parameters must use the `YYYY-MM-DD` format and require `date_type`, `from_date`, and `to_date` to all be present.
- Use the returned `results[].patent_number` values to fetch full patent details via [brevets-patents-ic-gc-ca/get-patent](get-patent.md).
- Data comes from Canadian Patents Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/brevets-patents-ic-gc-ca/search-patents.json`](../../../catalog/models/brevets-patents-ic-gc-ca/search-patents.json) · Store page: https://www.sandbase.ai/model/brevets-patents-ic-gc-ca/search-patents
