# IP Australia trade mark search Trademarks Advanced API: pricing, parameters and code examples

`search-ipaustralia-gov-au/search-trademarks-advanced` · data API · IP Australia trade mark search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ip-australia-trade-mark-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=search-ipaustralia-gov-au%2Fsearch-trademarks-advanced#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When the search needs filters beyond a free-text term.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=search-ipaustralia-gov-au%2Fsearch-trademarks-advanced#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=search-ipaustralia-gov-au%2Fsearch-trademarks-advanced#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "search-ipaustralia-gov-au/search-trademarks-advanced", "numbers": ["37184"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('search-ipaustralia-gov-au/search-trademarks-advanced', {'numbers': ['37184']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("search-ipaustralia-gov-au/search-trademarks-advanced", {
  "numbers": [
    "37184"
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
	result, err := c.Run(ctx, "search-ipaustralia-gov-au/search-trademarks-advanced", sandbase.Params{
		"numbers": []any{"37184"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/search-ipaustralia-gov-au/search-trademarks-advanced` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | object |  | Date range filter (dateType/fromDate/toDate). Dates must be ISO yyyy-MM-dd; the site silently ignores other formats.  |
| `kind` | string |  | Kind of mark (kind=).  |
| `page` | number |  | 0-based page (the site's p= parameter); 100 marks per page.  |
| `sort` | string |  | Sort field exactly as the site's sortBy= value: ID (trade mark number), STATUS_PRIORITY,ID (status), TEXT_DESCRIPTION_EXACT,ID (words), PRIORITY_DATE,ID, RENEWAL_DUE_DATE,ID, IR_INDICATOR,ID (international…  |
| `party` | object |  | Party name filter (nameField[0]/name[0]).  |
| `words` | array |  | Up to four single words (wv[i]/wt[i]). The register indexes word constituents one word at a time ('Say Hello' is indexed as SAY and HELLO), so a multi-word value such as a business name is split into one term per word,…  |
| `status` | string |  | Status group (status=).  |
| `classes` | array |  | Nice classes (classList=).  |
| `numbers` | array |  | Specific trade mark numbers (idList=).  |
| `attorney` | string |  | Attorney / address-for-service name (attorney=).  |
| `ir_number` | string |  | International registration number (ir=).  |
| `mark_type` | string |  | Special mark type (type=): certification, collective or defensive marks.  |
| `owner_acn` | string |  | Owner ACN/ARBN (oAcn=).  |
| `class_mode` | string |  | Class matching (ct=): A = associated classes, current (site default); S = single class only; P = associated classes, pre-2012 scheme.  |
| `descending` | boolean |  | Sort descending (the site's '-' prefix on sortBy).  |
| `image_terms` | array |  | Up to four image-description terms (iv[i]/it[i]), e.g. 'koala'.  |
| `search_record` | string |  | A search_record uuid returned by an earlier call. When given, the filters are ignored and the saved search is paged directly (no new search is created). Unknown or expired records fail with not_found. Pattern:…  |
| `image_operator` | string |  | How several image terms combine (ieOp[i] and irOp).  |
| `words_operator` | string |  | How several word terms combine (weOp[i] and wrOp).  |
| `endorsement_text` | string |  | Text searched in endorsements (endo=).  |
| `goods_services_text` | string |  | Text searched in goods and services descriptions (gsd=).  |

## Details

This API performs advanced searches on the IP Australia trade mark register using granular criteria such as trade mark numbers, word terms, Nice classes, party details, and filing dates. It returns a paginated list of matching marks along with a unique search record identifier for subsequent pagination. For broader free-text searches without specific register filters, use the [search-ipaustralia-gov-au/search-trademarks](search-trademarks.md) API.

### Use cases

- Look up specific trade mark registration records by their application or registration numbers.
- Monitor trade mark filings within specific Nice classes assigned to a competitor or applicant name.
- Track pending or renewal-due marks filtered by status groups and filing date ranges.
- Retrieve registered trade marks that match specific image descriptions and constituent word terms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/search-ipaustralia-gov-au/search-trademarks-advanced" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"numbers": ["37184"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `attorney` | string | No | Attorney / address-for-service name (attorney=). |
| `class_mode` | string | No | Class matching (ct=): A = associated classes, current (site default); S = single class only; P = associated classes, pre-2012 scheme. |
| `classes` | array<number> | No | Nice classes (classList=). |
| `date` | object | No | Date range filter (dateType/fromDate/toDate). Dates must be ISO yyyy-MM-dd; the site silently ignores other formats. |
| `descending` | boolean | No | Sort descending (the site's '-' prefix on sortBy). |
| `endorsement_text` | string | No | Text searched in endorsements (endo=). |
| `goods_services_text` | string | No | Text searched in goods and services descriptions (gsd=). |
| `image_operator` | string | No | How several image terms combine (ieOp[i] and irOp). |
| `image_terms` | array<string> | No | Up to four image-description terms (iv[i]/it[i]), e.g. 'koala'. |
| `ir_number` | string | No | International registration number (ir=). |
| `kind` | string | No | Kind of mark (kind=). |
| `mark_type` | string | No | Special mark type (type=): certification, collective or defensive marks. |
| `numbers` | array<string> | No | Specific trade mark numbers (idList=). |
| `owner_acn` | string | No | Owner ACN/ARBN (oAcn=). |
| `page` | number | No | 0-based page (the site's p= parameter); 100 marks per page. |
| `party` | object | No | Party name filter (nameField[0]/name[0]). |
| `search_record` | string | No | A search_record uuid returned by an earlier call. When given, the filters are ignored and the saved search is paged directly (no new search is created). Unknown or expired records fail with not_found. Pattern: ^[0-9a-fA-F-]{36}$. |
| `sort` | string | No | Sort field exactly as the site's sortBy= value: ID (trade mark number), STATUS_PRIORITY,ID (status), TEXT_DESCRIPTION_EXACT,ID (words), PRIORITY_DATE,ID, RENEWAL_DUE_DATE,ID, IR_INDICATOR,ID (international registration). Omit for the site's default order. |
| `status` | string | No | Status group (status=). |
| `words` | array<string> | No | Up to four single words (wv[i]/wt[i]). The register indexes word constituents one word at a time ('Say Hello' is indexed as SAY and HELLO), so a multi-word value such as a business name is split into one term per word, AND-combined; at most four words in total across all terms (invalid_input beyond that). For a free-text phrase use search_trademarks. |
| `words_operator` | string | No | How several word terms combine (weOp[i] and wrOp). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "criteria": [
    {
      "label": "Trade mark number",
      "value": "37184"
    }
  ],
  "first_index": 1,
  "last_index": 1,
  "next_page": null,
  "observed_at_ms": 1798442269462,
  "page": 0,
  "page_size": 100,
  "results": [
    {
      "classes": [
        "29"
      ],
      "detail_url": "https://search.ipaustralia.gov.au/trademarks/search/view/37184",
      "image_description": null,
      "image_url": null,
      "number": "37184",
      "owners": [],
      "status": "Registered",
      "status_detail": "Renewal due",
      "words": "VEGEMITE"
    }
  ],
  "search_record": "2efae700-3500-4dd2-be97-0c4d06bcd1ce",
  "source_url": "https://search.ipaustralia.gov.au/trademarks/search/result?s=2efae700-3500-4dd2-be97-0c4d06bcd1ce&p=0",
  "status_counts": null,
  "total": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of trade marks matching the search criteria across all pages. |
| `search_record` | A 36-character UUID representing the cached search session, used to request subsequent pages without re-executing filters. |
| `page` | The zero-based index of the current results page. |
| `page_size` | The maximum number of records returned per page, fixed at 100. |
| `next_page` | The zero-based index of the following page, or null if there are no more results. |
| `criteria[].label` | The human-readable description of an applied search filter. |
| `criteria[].value` | The specific query value applied to the corresponding filter criterion. |
| `results[].number` | The unique official Australian trade mark identification number as a string. |
| `results[].status` | The primary legal standing of the trade mark, such as 'Registered' or 'Pending'. |
| `results[].classes[]` | A Nice classification code associated with the goods or services covered by the mark. |

### Notes

- To paginate, provide the returned `search_record` UUID alongside the zero-based `page` number; all other filter arguments are ignored when `search_record` is present.
- Word queries in `words` accept up to four individual words, as the register indexes single-word constituents rather than phrases.
- Dates within the `date` filter must use the ISO `yyyy-MM-dd` format; any other format is silently ignored by the registry.
- Detailed mark specifications, images, and full applicant histories can be retrieved using [search-ipaustralia-gov-au/get-trademark](get-trademark.md).
- Data comes from IP Australia trade mark search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/search-ipaustralia-gov-au/search-trademarks-advanced.json`](../../../catalog/models/search-ipaustralia-gov-au/search-trademarks-advanced.json) · Store page: https://www.sandbase.ai/model/search-ipaustralia-gov-au/search-trademarks-advanced
