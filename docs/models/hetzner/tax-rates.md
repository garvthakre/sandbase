# Hetzner pricing Tax Rates API: pricing, parameters and code examples

`hetzner/tax-rates` · data API · Hetzner pricing · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hetzner-pricing.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hetzner%2Ftax-rates#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a net Hetzner price into the gross price for a customer country.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hetzner%2Ftax-rates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hetzner%2Ftax-rates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hetzner/tax-rates", "country_code": "DE"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hetzner/tax-rates', {'country_code': 'DE'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hetzner/tax-rates", {
  "country_code": "DE"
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
	result, err := c.Run(ctx, "hetzner/tax-rates", sandbase.Params{
		"country_code": "DE",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hetzner/tax-rates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `country_code` | string |  | Optional ISO 3166-1 alpha-2 filter; `OT` is Hetzner's 'all other countries' row. Unknown codes return an empty list. Pattern: ^[A-Za-z]{2}$.  |

## Details

This API returns the VAT percentages Hetzner applies to customer invoices by country. It accepts an optional two-letter ISO country code parameter to filter for a specific rate, or returns all regional rates if no filter is provided. It is designed to compute gross checkout amounts from net catalog prices.

### Use cases

- Calculate localized gross prices by applying the customer's national VAT rate to net catalog listings.
- Display accurate end-consumer checkout estimates within hosting cost calculators.
- Verify VAT percentages applied to existing invoices against Hetzner's current tax table.
- Determine fallback tax obligations for international customers using the general non-EU rate entry.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hetzner/tax-rates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"country_code": "DE"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country_code` | string | No | Optional ISO 3166-1 alpha-2 filter; `OT` is Hetzner's 'all other countries' row. Unknown codes return an empty list. Pattern: ^[A-Za-z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "observed_at_ms": 1798477283668,
  "rates": [
    {
      "category": "EU",
      "country_code": "DE",
      "country_name_de": "Deutschland",
      "country_name_en": "Germany",
      "vat_percent": 19
    }
  ],
  "source_url": "https://website-price-api.hetzner.com/api/v1/tax-rates"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of tax rate records returned in the rates array. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the tax rate data was retrieved. |
| `source_url` | URL of the upstream price API endpoint where the rates were fetched. |
| `rates[]` | Array of tax rate objects matching the requested criteria. |
| `rates[].category` | Regional or tax category identifier, such as EU. |
| `rates[].country_code` | Two-letter ISO 3166-1 alpha-2 country code, or OT for all other unlisted countries. |
| `rates[].country_name_de` | Name of the country written in German. |
| `rates[].country_name_en` | Name of the country written in English. |
| `rates[].vat_percent` | Value Added Tax rate expressed as a percentage number. |

### Notes

- The country_code parameter requires a two-letter string matching the regular expression ^[A-Za-z]{2}$.
- Providing an unknown or invalid country code returns an empty rates array and a count of 0.
- Hetzner uses the country code OT to represent 'all other countries' not explicitly assigned an individual tax rate.
- These rates can be applied directly to net server costs retrieved from [hetzner/product-price](product-price.md) or [hetzner/cloud-servers](cloud-servers.md).
- Data comes from Hetzner pricing and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hetzner/tax-rates.json`](../../../catalog/models/hetzner/tax-rates.json) · Store page: https://www.sandbase.ai/model/hetzner/tax-rates
