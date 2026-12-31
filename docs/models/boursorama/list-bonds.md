# Boursorama Bond Search API: pricing, parameters and code examples

`boursorama/list-bonds` · data API · Boursorama · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/boursorama.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boursorama%2Flist-bonds#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search European bonds by market code, maturity, category, and coupon nature. Get yield to maturity, duration, coupon rates, and pricing metrics.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boursorama%2Flist-bonds#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boursorama%2Flist-bonds#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boursorama/list-bonds"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boursorama/list-bonds', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boursorama/list-bonds", {});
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
	result, err := c.Run(ctx, "boursorama/list-bonds", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/boursorama/list-bonds` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `letter` | string |  | Initial letter of the issuer name. Pattern: ^[A-Z]$.  |
| `market` | string |  | Market code: PAR Paris, AMS Amsterdam, BEL Bruxelles, LIS Lisbonne, ESP Madrid, IBS Xetra, ZRH Zurich, ISE LSE domestic, NYS Nyse, NYA Nyse Arca, NAS Nasdaq, NAP Nasdaq OTC, ASE Amex, TOR Toronto, VAN TSX Venture.  |
| `nature` | string |  | Coupon nature.  |
| `activity` | string |  | Recent trading activity filter.  |
| `category` | string |  | Issuer category: corporate (`Emprunt d'Entreprise`) or government (`Emprunt d'Etat`).  |
| `issuance` | string |  | Issuance age bucket.  |
| `maturity` | string |  | Maturity bucket.  |
| `bond_type` | string |  | Bond type.  |

## Details

This API returns a paginated list of bonds quoted on European and global exchanges, defaulting to Euronext Paris (PAR). It accepts optional screening filters such as market code, issuer category, maturity range, coupon nature, trading activity, and issuer initial letter. Each entry includes pricing metrics, yield to maturity, coupon rates, duration, and maturity dates.

### Use cases

- Screen for corporate bonds on Euronext Paris matching specific maturity and yield criteria.
- Identify zero-coupon or fixed-rate debt instruments issued by specific financial institutions.
- Monitor short-duration sovereign or corporate debt approaching maturity.
- Retrieve valid bond symbols to inspect order books and eligibility via the [boursorama/get-bond](get-bond.md) endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boursorama/list-bonds" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `activity` | string | No | Recent trading activity filter. |
| `bond_type` | string | No | Bond type. |
| `category` | string | No | Issuer category: corporate (`Emprunt d'Entreprise`) or government (`Emprunt d'Etat`). |
| `issuance` | string | No | Issuance age bucket. |
| `letter` | string | No | Initial letter of the issuer name. Pattern: ^[A-Z]$. |
| `market` | string | No | Market code: PAR Paris, AMS Amsterdam, BEL Bruxelles, LIS Lisbonne, ESP Madrid, IBS Xetra, ZRH Zurich, ISE LSE domestic, NYS Nyse, NYA Nyse Arca, NAS Nasdaq, NAP Nasdaq OTC, ASE Amex, TOR Toronto, VAN TSX Venture. |
| `maturity` | string | No | Maturity bucket. |
| `nature` | string | No | Coupon nature. |
| `page` | number | No | Page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bonds": [
    {
      "coupon_rate_pct": 0,
      "duration": 8.53,
      "issue_price_pct": 100,
      "last": 95.4,
      "maturity_date": "2035-07-09",
      "name": "CRED AG CIB FIN 0% 09/07/35 EUR",
      "symbol": "1rPFR1CIBLU0838",
      "url": "https://www.boursorama.com/bourse/obligations/cours/1rPFR1CIBLU0838/",
      "variation_pct": -0.09,
      "yield_to_maturity_pct": 4.65
    }
  ],
  "count": 20,
  "filters": {
    "activity": "all",
    "bond_type": "all",
    "category": "corporate",
    "issuance": "all",
    "letter": null,
    "market": "PAR",
    "maturity": "all",
    "nature": "all"
  },
  "has_next_page": true,
  "last_page": 54,
  "next_page": 2,
  "observed_at_ms": 1798474676090,
  "page": 1,
  "source_url": "https://www.boursorama.com/bourse/taux/obligations/palmares?bonds_filter%5Bcategory%5D=1&bonds_filter%5Bmarket%5D=PAR&bonds_filter%5Btype%5D=0&bonds_filter%5..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bonds[].symbol` | Unique instrument identifier used to query detailed bond data in related endpoints. |
| `bonds[].name` | Full descriptive name of the bond, typically including issuer, coupon rate, maturity date, and currency. |
| `bonds[].last` | Last traded price expressed as a percentage of the bond's nominal value. |
| `bonds[].variation_pct` | Daily price change expressed as a percentage. |
| `bonds[].issue_price_pct` | Original issuance price expressed as a percentage of nominal value. |
| `bonds[].coupon_rate_pct` | Annual coupon interest rate expressed as a percentage. |
| `bonds[].yield_to_maturity_pct` | Estimated annual rate of return if held until maturity, expressed as a percentage. |
| `bonds[].duration` | Macaulay or modified duration in years, measuring bond price sensitivity to interest rate changes. |
| `bonds[].maturity_date` | Bond redemption date formatted as YYYY-MM-DD. |
| `has_next_page` | Boolean flag indicating whether further pages of results exist. |

### Notes

- Results are returned in pages of 20 items; traverse pages using the `page` query parameter alongside `has_next_page` and `last_page`.
- The `letter` parameter requires a single uppercase alphabetical character (`^[A-Z]$`) to filter by issuer name.
- To retrieve full details like nominal amount, PEA eligibility, or the order book for a given bond, pass `bonds[].symbol` to [boursorama/get-bond](get-bond.md).
- Data comes from Boursorama and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boursorama/list-bonds.json`](../../../catalog/models/boursorama/list-bonds.json) · Store page: https://www.sandbase.ai/model/boursorama/list-bonds
