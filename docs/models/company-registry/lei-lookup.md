# Company Registry LEI by Registration Number API: pricing, parameters and code examples

`company-registry/lei-lookup` · data API · Company Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/company-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=company-registry%2Flei-lookup#inspect)

**Price:** $0.001188 per run in this example (actual price may vary) · **Modes:** sync

Look up a company's Legal Entity Identifier (LEI) using its national registration number. Returns LEI records alongside the entity name, country, and issuing registration authority.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.001188 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.001188)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=company-registry%2Flei-lookup#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=company-registry%2Flei-lookup#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "company-registry/lei-lookup", "registration_id": "775670417"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('company-registry/lei-lookup', {'registration_id': '775670417'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("company-registry/lei-lookup", {
  "registration_id": "775670417"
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
	result, err := c.Run(ctx, "company-registry/lei-lookup", sandbase.Params{
		"registration_id": "775670417",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/company-registry/lei-lookup` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page_token` | string |  | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call, and the last page has no…  |
| `registration_id` | string | yes | The company's number in its national register, such as the French SIREN 775670417.  |

## Details

This endpoint retrieves Legal Entity Identifier (LEI) records associated with a national company registration number. Because identical numbers can exist across multiple jurisdictions, each record includes the country code and registration authority to distinguish between entities. Requests require a registration number and accept an optional pagination token.

### Use cases

- Match a local company registration code like a French SIREN to an international LEI.
- Verify counterparty identity for international financial transactions and regulatory filings.
- Identify the registration authority and legal name associated with an unfamiliar business number.
- Distinguish between corporations sharing the same national ID number in different jurisdictions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/company-registry/lei-lookup" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"registration_id": "775670417"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `registration_id` | string | Yes | The company's number in its national register, such as the French SIREN 775670417. |
| `page_token` | string | No | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call, and the last page has no next_page_token. French officers come in one call and do not take it. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "lei_lookup",
  "count": 1,
  "next_page_token": null,
  "pagination": {
    "has_more": false,
    "page": 1,
    "stop_reason": "end_of_list"
  },
  "platform": "company_registry",
  "results": [
    {
      "address": "22 AVENUE MONTAIGNE, PARIS, FR-75C, 75008, FR",
      "bic_codes": [
        "LVMHFRPPXXX"
      ],
      "city": "PARIS",
      "collected_at": "2026-12-27T14:48:16+00:00",
      "company_id": "IOG4E947OATN0KJYSD45",
      "country": "FR",
      "founded_on": "1970-12-31T23:00:00+00:00",
      "jurisdiction": "FR",
      "legal_form": "TPNT",
      "lei": "IOG4E947OATN0KJYSD45",
      "license": "CC0 1.0",
      "name": "LVMH MOET HENNESSY LOUIS VUITTON",
      "platform": "company_registry",
      "postal_code": "75008",
      "rank": 1,
      "registration_authority": "RA000189",
      "registration_id": "775670417",
      "registry": "gleif",
      "source_registry": "GLEIF Global LEI Index",
      "status": "active",
      "total_count": 1,
      "updated_at": "2026-12-16T21:03:18+00:00",
      "url": "https://search.gleif.org/#/record/IOG4E947OATN0KJYSD45"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].lei` | The Legal Entity Identifier string assigned to the business. |
| `results[].registration_id` | The national company registration number queried. |
| `results[].registration_authority` | The identifier of the national authority that issued the company number. |
| `results[].country` | The two-letter country code of the entity's jurisdiction. |
| `results[].name` | The legal name of the entity associated with the LEI. |
| `results[].source_registry` | The registry database providing the company information. |
| `results[].license` | The open-data terms governing the record. |
| `next_page_token` | The pagination token required to fetch the next set of results, or null when on the final page. |

### Notes

- Pass the national identifier such as a French SIREN in registration_id.
- Multiple entities across different countries can share the same registration number; inspect country and registration_authority to separate them.
- Results return up to 20 entries per page; pass next_page_token into page_token on subsequent calls until it returns null.

### Pricing

$0.001188 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/company-registry/lei-lookup.json`](../../../catalog/models/company-registry/lei-lookup.json) · Store page: https://www.sandbase.ai/model/company-registry/lei-lookup
