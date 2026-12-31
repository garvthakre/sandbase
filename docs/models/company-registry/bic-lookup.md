# Company Registry SWIFT and BIC Details API: pricing, parameters and code examples

`company-registry/bic-lookup` · data API · Company Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/company-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=company-registry%2Fbic-lookup#inspect)

**Price:** $0.001188 per run in this example (actual price may vary) · **Modes:** sync

Look up company profiles and legal entity details associated with a SWIFT or BIC code. Returns organization status, addresses, LEIs, and linked BIC identifiers.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.001188 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.001188)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=company-registry%2Fbic-lookup#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=company-registry%2Fbic-lookup#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "company-registry/bic-lookup", "bic": "DEUTDEFFXXX"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('company-registry/bic-lookup', {'bic': 'DEUTDEFFXXX'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("company-registry/bic-lookup", {
  "bic": "DEUTDEFFXXX"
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
	result, err := c.Run(ctx, "company-registry/bic-lookup", sandbase.Params{
		"bic": "DEUTDEFFXXX",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/company-registry/bic-lookup` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `bic` | string | yes | An 8- or 11-character SWIFT/BIC code such as DEUTDEFFXXX.  |
| `limit` | integer |  | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or…  |

## Details

This endpoint retrieves bank and company information tied to a SWIFT/BIC code. It requires an 8- or 11-character BIC code and accepts an optional result limit. Responses include legal entity identifiers, registration numbers, registered addresses, and operational status.

### Use cases

- Verify the legal entity name and operational status behind a bank routing code.
- Map SWIFT or BIC codes to Legal Entity Identifiers for compliance reporting.
- Retrieve registered and headquarters addresses for counterparty due diligence.
- Identify all alternative BIC codes associated with a single financial institution.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/company-registry/bic-lookup" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"bic": "DEUTDEFFXXX"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bic` | string | Yes | An 8- or 11-character SWIFT/BIC code such as DEUTDEFFXXX. |
| `limit` | integer | No | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or without limit, whatever the value. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "bic_lookup",
  "count": 1,
  "platform": "company_registry",
  "results": [
    {
      "bic_codes": [
        "DBSCESMMXXX"
      ],
      "collected_at": "2026-12-27T14:48:16+00:00",
      "country": "DE",
      "headquarters_address": "Taunusanlage 12, Frankfurt am Main, DE-HE, 60325, DE",
      "jurisdiction": "DE",
      "legal_form": "6QQB",
      "lei": "7LTWFZYICNSX8D621K86",
      "license": "CC0 1.0",
      "name": "DEUTSCHE BANK AKTIENGESELLSCHAFT",
      "platform": "company_registry",
      "rank": 1,
      "registered_address": "Taunusanlage 12, Frankfurt am Main, DE-HE, 60325, DE",
      "registration_id": "HRB 30000",
      "source_registry": "GLEIF Global LEI Index",
      "status": "active",
      "url": "https://search.gleif.org/#/record/7LTWFZYICNSX8D621K86"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].name` | The official legal name of the entity. |
| `results[].lei` | The Legal Entity Identifier assigned to the organization. |
| `results[].status` | The current operating status of the entity. |
| `results[].bic_codes[]` | A SWIFT or BIC code assigned to the institution. |
| `results[].registered_address` | The formal registered address of the legal entity. |
| `results[].headquarters_address` | The main operational headquarters address of the company. |
| `results[].registration_id` | The local corporate registry identification number. |
| `results[].source_registry` | The name of the database or register providing the record. |

### Notes

- The bic parameter must be an 8- or 11-character alphanumeric code such as DEUTDEFFXXX.
- The limit parameter accepts an integer of 1 or greater to restrict the number of matching records returned.
- Each returned record includes source registry and license metadata for attribution requirements.

### Pricing

$0.001188 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/company-registry/bic-lookup.json`](../../../catalog/models/company-registry/bic-lookup.json) · Store page: https://www.sandbase.ai/model/company-registry/bic-lookup
