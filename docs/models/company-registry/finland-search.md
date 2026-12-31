# Company Registry Finnish Business Search API: pricing, parameters and code examples

`company-registry/finland-search` · data API · Company Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/company-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=company-registry%2Ffinland-search#inspect)

**Price:** $0.038395 per run in this example (actual price may vary) · **Modes:** sync

Search Finnish companies by name, municipality, or industry classification. Returns company identifiers, operational status, addresses, and registration records.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.038395 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.038395)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=company-registry%2Ffinland-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=company-registry%2Ffinland-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "company-registry/finland-search", "keyword": "Nokia"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('company-registry/finland-search', {'keyword': 'Nokia'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("company-registry/finland-search", {
  "keyword": "Nokia"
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
	result, err := c.Run(ctx, "company-registry/finland-search", sandbase.Params{
		"keyword": "Nokia",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/company-registry/finland-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | A Finnish city such as Helsinki or Espoo.  |
| `keyword` | string |  | Company name or part of it, 1 to 100 characters, such as Siemens. In search, Taiwan, Singapore and the US states need at least 2; record Taiwanese names in Traditional Chinese, as registered. france_search also takes a…  |
| `legal_form` | string |  | A Finnish legal form code such as OY (limited company) or OYJ (public limited company). Use it with keyword, city or industry_code.  |
| `page_token` | string |  | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call, and the last page has no…  |
| `industry_code` | string |  | Industry code: a French NAF code such as 68.20B, with or without the dot, in france_search and france_nearby; a Finnish TOL code of 2 to 5 digits such as 70100 in finland_search.  |
| `registered_after` | string |  | Only companies registered on or after this date, as YYYY-MM-DD. Use it with keyword, city or industry_code.  |

## Details

Search Finnish business entities using a company name, city, or TOL industry code. The endpoint returns lists of registered organizations alongside addresses, identification numbers, and official statuses. Optional filters narrow results by legal structure and registration date.

### Use cases

- Verify business identification numbers and corporate status for Finnish vendors.
- List active enterprises located in a specific Finnish municipality.
- Filter organizations by their assigned Finnish TOL industry classification code.
- Check alternative and historical trade names associated with a Finnish company.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/company-registry/finland-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "Nokia"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | A Finnish city such as Helsinki or Espoo. |
| `industry_code` | string | No | Industry code: a French NAF code such as 68.20B, with or without the dot, in france_search and france_nearby; a Finnish TOL code of 2 to 5 digits such as 70100 in finland_search. |
| `keyword` | string | No | Company name or part of it, 1 to 100 characters, such as Siemens. In search, Taiwan, Singapore and the US states need at least 2; record Taiwanese names in Traditional Chinese, as registered. france_search also takes a SIREN or SIRET, and there and in finland_search it can be left out when another condition is given. search_suggest accepts a partial or misspelled name. |
| `legal_form` | string | No | A Finnish legal form code such as OY (limited company) or OYJ (public limited company). Use it with keyword, city or industry_code. |
| `page_token` | string | No | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call, and the last page has no next_page_token. French officers come in one call and do not take it. |
| `registered_after` | string | No | Only companies registered on or after this date, as YYYY-MM-DD. Use it with keyword, city or industry_code. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "finland_search",
  "count": 20,
  "next_page_token": "pt1.tyMMB1Mi-sra0mI77U_Ty4xH4VGjrxhqcFAP1qYUe3v4yxoB6t8JFg6kXwAuhLkcUXPEVjLYeArDveq8TeDWFkxLWueNr8D0aq6CMYzYg__3ScB9SXWC7mefURMWSaLP5ZsFB8eT2RSsDaUfv4JDwMwTt...",
  "pagination": {
    "has_more": true,
    "page": 1,
    "stop_reason": null
  },
  "platform": "company_registry",
  "results": [
    {
      "address": "Arkadiankatu 6 00100 HELSINGFORS",
      "city": "HELSINGFORS",
      "collected_at": "2026-12-27T14:48:14+00:00",
      "company_id": "0194099-3",
      "founded_on": "1975-01-10",
      "industry": "Physiotherapy activities",
      "industry_code": "86950",
      "legal_form": "Limited company",
      "license": "CC BY 4.0",
      "name": "Fysios Mehiläinen Oy",
      "other_names": [
        "Fysios Oy"
      ],
      "platform": "company_registry",
      "postal_code": "00100",
      "rank": 1,
      "registered_entry_count": 6,
      "source_registry": "Finland PRH YTJ Open Data",
      "status": "closed",
      "total_count": 995,
      "trade_register_status": "4",
      "updated_at": "2026-10-22T03:50:01+00:00",
      "url": "https://tietopalvelu.ytj.fi/yritys/0194099-3"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].name` | Official registered name of the business entity. |
| `results[].company_id` | Unique Finnish business identity code (Y-tunnus). |
| `results[].status` | Current operational state, marked as active or closed. |
| `results[].legal_form` | Corporate structure classification, such as a limited company. |
| `results[].industry_code` | Standard Finnish TOL industry classification code consisting of 2 to 5 digits. |
| `results[].city` | Municipality where the business headquarters or main premises reside. |
| `results[].founded_on` | Date of business establishment in YYYY-MM-DD format. |
| `next_page_token` | Cursor string passed to page_token to retrieve the subsequent page of results. |

### Notes

- Pass at least one search criterion among keyword, city, or industry_code.
- Pagination yields up to 20 results per call; pass next_page_token into page_token for subsequent pages.
- Companies that have ceased operations return with status set to closed.
- The registered_after parameter requires dates formatted as YYYY-MM-DD.

### Pricing

$0.038395 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/company-registry/finland-search.json`](../../../catalog/models/company-registry/finland-search.json) · Store page: https://www.sandbase.ai/model/company-registry/finland-search
