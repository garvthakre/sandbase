# TED (Tenders Electronic Daily) Search Notices API: pricing, parameters and code examples

`ted-europa-eu/search-notices` · data API · TED (Tenders Electronic Daily) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ted-tenders-electronic-daily.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ted-europa-eu%2Fsearch-notices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find EU public tenders, awards or prior information notices by country, sector (CPV), keyword or date; take a `publication_number` into get_notice for lots, winners, description and every link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ted-europa-eu%2Fsearch-notices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ted-europa-eu%2Fsearch-notices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ted-europa-eu/search-notices", "buyer_countries": ["DEU"], "limit": 5, "notice_types": ["competition"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ted-europa-eu/search-notices', {'buyer_countries': ['DEU'], 'limit': 5, 'notice_types': ['competition']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ted-europa-eu/search-notices", {
  "buyer_countries": [
    "DEU"
  ],
  "limit": 5,
  "notice_types": [
    "competition"
  ]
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
	result, err := c.Run(ctx, "ted-europa-eu/search-notices", sandbase.Params{
		"buyer_countries": []any{"DEU"},
		"limit": 5,
		"notice_types": []any{"competition"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ted-europa-eu/search-notices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; page x limit may not exceed 15,000 (TED's window). Use scroll for deeper result sets.  |
| `sort` | string |  | Order: publication number (newest first by default) or tender deadline.  |
| `limit` | number |  | Notices per page.  |
| `query` | string |  | TED expert query (https://ted.europa.eu/en/search/expert-search syntax), e.g. `buyer-country=FRA AND classification-cpv=45000000`. AND-combined with the structured filters; a trailing `SORT BY` clause is honoured and…  |
| `scope` | string |  | all: every notice since TED's online archive start; active: notices still open for tenders, meaning at least one lot's tender deadline is today or later (notices without a tender deadline, such as awards, are left…  |
| `cursor` | string |  | `next_cursor` from a previous call: a page number in page mode, an opaque scroll token in scroll mode (valid until 24 h after the next OJ S issue).  |
| `scroll` | boolean |  | Use TED's scroll (ITERATION) mode: no 15,000-result window, follow `next_cursor`. Keep the same filters on every call.  |
| `keywords` | string |  | Text searched in the notice full text (TED FT~). Matched as one exact phrase by default, so audyt energetyczny only finds notices with those words side by side. For a list of separate words, pass keywords_match=all to…  |
| `cpv_codes` | array |  | CPV codes (8 digits, check digit optional). TED matches hierarchically: 72000000 also finds 72200000 and 72266000.  |
| `deadline_to` | string |  | Latest tender deadline (any lot), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `notice_types` | array |  | Notice categories (TED form types): prior_information (planning), competition (contract notices), award (results), contract_modification, change (corrigenda), consultation (market consultation), business_registration.  |
| `published_to` | string |  | Latest publication date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `deadline_from` | string |  | Earliest tender deadline (any lot), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `keywords_match` | string |  | How keywords match: phrase is the default and needs the exact phrase; all needs every word anywhere in the notice; any needs at least one word. If a multi-word phrase search finds nothing, retry with…  |
| `published_from` | string |  | Earliest publication date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `buyer_countries` | array |  | Buyer countries, ISO 3166-1 alpha-3 (DEU) or alpha-2 for EU/EEA/candidate countries (DE). Any listed country matches.  |

## Details

This API searches European public procurement notices published on Tenders Electronic Daily (TED) and returns structured metadata including titles, buyers, CPV codes, submission deadlines, and document links. It accepts filtering parameters such as buyer country codes, hierarchical CPV classifications, date ranges, full-text keywords, notice types, and raw TED expert query strings. Results can be navigated using standard page numbers or an unbounded cursor-based scroll mode.

### Use cases

- Monitor newly published public procurement competitions matching specific CPV industry codes in target countries.
- Track upcoming tender submission deadlines across the European Union for active contracts.
- Identify contract award notices to analyze winning contractors and procurement values by sector.
- Retrieve publication numbers to fetch complete tender descriptions, lots, and awardee details using [ted-europa-eu/get-notice](get-notice.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ted-europa-eu/search-notices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"buyer_countries": ["DEU"], "limit": 5, "notice_types": ["competition"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `buyer_countries` | array<string> | No | Buyer countries, ISO 3166-1 alpha-3 (DEU) or alpha-2 for EU/EEA/candidate countries (DE). Any listed country matches. |
| `cpv_codes` | array<string> | No | CPV codes (8 digits, check digit optional). TED matches hierarchically: 72000000 also finds 72200000 and 72266000. |
| `cursor` | string | No | `next_cursor` from a previous call: a page number in page mode, an opaque scroll token in scroll mode (valid until 24 h after the next OJ S issue). |
| `deadline_from` | string | No | Earliest tender deadline (any lot), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `deadline_to` | string | No | Latest tender deadline (any lot), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `keywords` | string | No | Text searched in the notice full text (TED FT~). Matched as one exact phrase by default, so audyt energetyczny only finds notices with those words side by side. For a list of separate words, pass keywords_match=all to match every word anywhere, or keywords_match=any for at least one. At most 12 words. |
| `keywords_match` | string | No | How keywords match: phrase is the default and needs the exact phrase; all needs every word anywhere in the notice; any needs at least one word. If a multi-word phrase search finds nothing, retry with keywords_match=all. In all and any, a double-quoted part still matches as a phrase. |
| `limit` | number | No | Notices per page. |
| `notice_types` | array<string> | No | Notice categories (TED form types): prior_information (planning), competition (contract notices), award (results), contract_modification, change (corrigenda), consultation (market consultation), business_registration. |
| `page` | number | No | 1-based page; page x limit may not exceed 15,000 (TED's window). Use scroll for deeper result sets. |
| `published_from` | string | No | Earliest publication date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `published_to` | string | No | Latest publication date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `query` | string | No | TED expert query (https://ted.europa.eu/en/search/expert-search syntax), e.g. `buyer-country=FRA AND classification-cpv=45000000`. AND-combined with the structured filters; a trailing `SORT BY` clause is honoured and conflicts with `sort`. |
| `scope` | string | No | all: every notice since TED's online archive start; active: notices still open for tenders, meaning at least one lot's tender deadline is today or later (notices without a tender deadline, such as awards, are left out); latest: only the current OJ S issue. |
| `scroll` | boolean | No | Use TED's scroll (ITERATION) mode: no 15,000-result window, follow `next_cursor`. Keep the same filters on every call. |
| `sort` | string | No | Order: publication number (newest first by default) or tender deadline. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "next_cursor": "2",
  "next_page": 2,
  "observed_at_ms": 1798442267559,
  "page": 1,
  "query": {
    "expert_query": "buyer-country IN (DEU) AND form-type IN (competition) SORT BY publication-number DESC",
    "limit": 5,
    "mode": "page",
    "scope": "all",
    "sort": "newest"
  },
  "records": [
    {
      "attribution": {
        "licence": "Commission reuse policy (Decision 2011/833/EU); editorial content CC BY 4.0",
        "licence_url": "https://ted.europa.eu/en/legal-notice#copyright",
        "text": "© European Union, https://ted.europa.eu"
      },
      "buyer_countries": [
        "DEU"
      ],
      "buyer_name_language": "deu",
      "buyer_names": [
        "Klinikum Region Hannover GmbH"
      ],
      "contract_nature": "services",
      "cpv_codes": [
        "71321000"
      ],
      "deadline": null,
      "deadline_dates": [],
      "deadline_time": null,
      "estimated_value": 1,
      "estimated_value_currency": "EUR",
      "estimated_value_scope": "procedure",
      "form_type": "competition",
      "links": {
        "html": "https://ted.europa.eu/en/notice/-/detail/904827-2026",
        "language": "ENG",
        "pdf": "https://ted.europa.eu/en/notice/904827-2026/pdf",
        "xml": "https://ted.europa.eu/en/notice/904827-2026/xml"
      },
      "main_cpv": "71321000",
      "notice_category": "competition",
      "notice_type": "cn-standard",
      "official_languages": [
        "DEU"
      ],
      "procedure_title": "KRH Psychiatrie Langenhagen- Planungsleistung TA-ELT",
      "procedure_title_language": "deu",
      "procedure_type": "neg-w-call",
      "publication_date": "2026-12-28",
      "publication_number": "904827-2026",
      "title": "Germany – Engineering design services for mechanical and electrical installations for buildings – KRH Psychiatrie Langenhagen- Planungsleistung TA-ELT",
      "title_language": "eng"
    }
  ],
  "source_url": "https://api.ted.europa.eu/v3/notices/search",
  "timed_out": false,
  "total_count": 628433
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of notices matching the query criteria across all pages. |
| `records[].publication_number` | Unique TED publication identifier formatted as notice number and year. |
| `records[].title` | Title of the procurement notice, returned in English when available. |
| `records[].buyer_names[]` | Official names of the contracting authorities or purchasing entities. |
| `records[].buyer_countries[]` | Country codes of the contracting authorities in ISO 3166-1 alpha-3 or alpha-2 format. |
| `records[].cpv_codes[]` | Common Procurement Vocabulary (CPV) classification codes assigned to the notice. |
| `records[].publication_date` | Publication date of the notice in YYYY-MM-DD format. |
| `records[].deadline` | Earliest tender submission deadline among all lots in YYYY-MM-DD format, or null if not applicable. |
| `records[].estimated_value` | Estimated total value of the contract as a numeric value, or null if not provided. |
| `records[].links.html` | Direct URL to view the notice on the official TED web portal. |

### Notes

- Standard page pagination restricts results to a window where page multiplied by limit does not exceed 15,000; set scroll to true and follow next_cursor for unbounded deep pagination.
- All date filters (published_from, published_to, deadline_from, deadline_to) require YYYY-MM-DD format.
- A total_count of 0 and an empty records array is a standard valid response indicating no notices matched the criteria.
- You can take any records[].publication_number and query [ted-europa-eu/get-notice](get-notice.md) to inspect individual lot breakdowns, awarded suppliers, and full descriptions.
- Data comes from TED (Tenders Electronic Daily) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ted-europa-eu/search-notices.json`](../../../catalog/models/ted-europa-eu/search-notices.json) · Store page: https://www.sandbase.ai/model/ted-europa-eu/search-notices
