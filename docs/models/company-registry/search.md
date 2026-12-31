# Company Registry Global Entity Search API: pricing, parameters and code examples

`company-registry/search` · data API · Company Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/company-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=company-registry%2Fsearch#inspect)

**Price:** $0.012 per run in this example (actual price may vary) · **Modes:** sync

Search registered companies by name across global and regional business registers. Returns up to 10 matching entities per page with identification numbers, addresses, and active statuses.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.012 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.012)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=company-registry%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=company-registry%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "company-registry/search", "keyword": "Siemens"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('company-registry/search', {'keyword': 'Siemens'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("company-registry/search", {
  "keyword": "Siemens"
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
	result, err := c.Run(ctx, "company-registry/search", sandbase.Params{
		"keyword": "Siemens",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/company-registry/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `status` | string |  | Status filter: all, active or inactive in search (with registry “gleif” or “fr”) and companies_by_country (which defaults to active); all, active or closed in france_search; all, active or resigned in officers, UK…  |
| `country` | string |  | Two-letter country code such as DE, US or GB. Required in companies_by_country; in search it works only with registry “gleif”.  |
| `keyword` | string | yes | Company name or part of it, 1 to 100 characters, such as Siemens. In search, Taiwan, Singapore and the US states need at least 2; record Taiwanese names in Traditional Chinese, as registered. france_search also takes a…  |
| `registry` | string |  | Which official register to use: gleif (worldwide, companies with an LEI), uk (Companies House), fr (France), cz (Czechia, detail only), tw (Taiwan, approved companies only), sg (Singapore), pl or pl_associations…  |
| `page_token` | string |  | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call, and the last page has no…  |

## Details

This endpoint queries official business registers for corporate entities matching a given name keyword. It defaults to the global GLEIF registry, with options to target national or state databases such as the UK, France, Singapore, Taiwan, and select US states. Results include entity identifiers, incorporation details, and official registry licenses.

### Use cases

- Verify legal entity names and registration numbers during merchant onboarding.
- Retrieve Legal Entity Identifier (LEI) codes for financial compliance and KYC reviews.
- Cross-reference company registration statuses across state databases in New York, Texas, and Oregon.
- Look up registered addresses and incorporation dates for business background checks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/company-registry/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "Siemens"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Company name or part of it, 1 to 100 characters, such as Siemens. In search, Taiwan, Singapore and the US states need at least 2; record Taiwanese names in Traditional Chinese, as registered. france_search also takes a SIREN or SIRET, and there and in finland_search it can be left out when another condition is given. search_suggest accepts a partial or misspelled name. |
| `country` | string | No | Two-letter country code such as DE, US or GB. Required in companies_by_country; in search it works only with registry “gleif”. |
| `page_token` | string | No | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call, and the last page has no next_page_token. French officers come in one call and do not take it. |
| `registry` | string | No | Which official register to use: gleif (worldwide, companies with an LEI), uk (Companies House), fr (France), cz (Czechia, detail only), tw (Taiwan, approved companies only), sg (Singapore), pl or pl_associations (Poland, companies or associations and foundations, detail only), or a US state in search: us_ny, us_pa, us_tx, us_co, us_or, us_ct. The default is gleif; officers takes uk (the default) or fr. |
| `status` | string | No | Status filter: all, active or inactive in search (with registry “gleif” or “fr”) and companies_by_country (which defaults to active); all, active or closed in france_search; all, active or resigned in officers, UK only. The default elsewhere is all. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search",
  "count": 10,
  "next_page_token": "pt1.jRD0q3Wugg93CwK-yymxQNeeCtc4LJHO-oBFD83tixvArjIe0MfaLWVMlPTyyFc_Tg_lVXy3j0BO3EhB8sEwHtbtowQcHIGcZTuVqzgX2ViCR_G6XlL9RUTPvy8yfDUZi1SWT45ZXia80fIKd_zrWTkOO...",
  "pagination": {
    "has_more": true,
    "page": 1,
    "stop_reason": null
  },
  "platform": "company_registry",
  "results": [
    {
      "address": "Werner-von-Siemens-Str. 1, c/o Siemens Aktiengesellschaft, München, DE-BY, 80333, DE",
      "city": "München",
      "collected_at": "2026-12-27T14:48:03+00:00",
      "company_id": "529900VGZ27M5ZHAEZ97",
      "country": "DE",
      "founded_on": "2013-10-14T22:00:00+00:00",
      "jurisdiction": "DE",
      "legal_form": "2HBR",
      "lei": "529900VGZ27M5ZHAEZ97",
      "license": "CC0 1.0",
      "name": "Siemens Advanta Solutions GmbH",
      "platform": "company_registry",
      "postal_code": "80333",
      "rank": 1,
      "registration_authority": "RA000304",
      "registration_id": "HRB 209510",
      "registry": "gleif",
      "source_registry": "GLEIF Global LEI Index",
      "status": "active",
      "total_count": 969,
      "updated_at": "2026-01-15T09:45:36+00:00",
      "url": "https://search.gleif.org/#/record/529900VGZ27M5ZHAEZ97"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `action` | The operation performed by the endpoint. |
| `count` | The number of matching company records returned in the current page. |
| `next_page_token` | A cursor string passed to page_token to retrieve the subsequent page of results. |
| `pagination.has_more` | A flag indicating whether additional pages of results are available. |
| `results[].company_id` | The primary unique identifier of the company within the selected register. |
| `results[].name` | The registered legal name of the entity. |
| `results[].lei` | The Legal Entity Identifier associated with the organization, if available. |
| `results[].status` | The current operating state of the business, such as active or inactive. |
| `results[].source_registry` | The specific official register that supplied the organization record. |
| `results[].license` | The open-data terms governing the reuse of the returned entity data. |

### Notes

- Searches for Taiwan, Singapore, and US states require a keyword of at least 2 characters, and Taiwanese names must use Traditional Chinese characters.
- The country filter only narrows results when using the default gleif registry, while status filtering is available only for gleif and fr.
- To paginate through results, pass next_page_token as page_token in the next call without modifying other query parameters.
- Registers for New York, Texas, and Oregon list only active or tax-paying entities, meaning an absent record does not guarantee a business does not exist.

### Pricing

$0.012 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/company-registry/search.json`](../../../catalog/models/company-registry/search.json) · Store page: https://www.sandbase.ai/model/company-registry/search
