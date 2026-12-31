# Bloomberg OpenFIGI Identifier Mapping API: pricing, parameters and code examples

`openfigi/map-identifier` · data API · Bloomberg OpenFIGI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bloomberg-openfigi.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openfigi%2Fmap-identifier#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

When you have a ticker, ISIN, CUSIP, SEDOL, or FIGI and want canonical OpenFIGI identifiers, security type, market sector, and exchange code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openfigi%2Fmap-identifier#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openfigi%2Fmap-identifier#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openfigi/map-identifier", "id_type": "TICKER", "id_value": "AAPL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openfigi/map-identifier', {'id_type': 'TICKER', 'id_value': 'AAPL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openfigi/map-identifier", {
  "id_type": "TICKER",
  "id_value": "AAPL"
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
	result, err := c.Run(ctx, "openfigi/map-identifier", sandbase.Params{
		"id_type": "TICKER",
		"id_value": "AAPL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openfigi/map-identifier` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id_type` | string | yes | OpenFIGI identifier type (for example 'TICKER', 'ID_ISIN', 'ID_CUSIP', 'ID_SEDOL', 'ID_BB_GLOBAL').  |
| `currency` | string |  | Optional ISO currency code filter (for example 'USD', 'EUR').  |
| `id_value` | string | yes | Identifier value to map (for example 'AAPL' or 'US0378331005').  |
| `mic_code` | string |  | Optional ISO 10383 MIC code filter (for example 'XNAS').  |
| `exch_code` | string |  | Optional two-letter exchange code filter (for example 'US', 'LN', 'GY').  |
| `market_sec_des` | string |  | Optional market sector description filter (for example 'Equity', 'Corp', 'Govt').  |

## Details

This API maps third-party financial security identifiers to canonical OpenFIGI instrument records. It requires an identifier type and identifier value, returning matching securities along with their exchange codes, composite FIGIs, and classification metadata.

### Use cases

- Resolving local exchange ticker symbols to globally unique OpenFIGI identifiers.
- Mapping ISIN or CUSIP numbers to composite and share-class level FIGIs.
- Disambiguating securities listed on multiple venues by filtering for exchange or MIC codes.
- Normalizing internal portfolio holdings to canonical security descriptions and asset types.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openfigi/map-identifier" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id_type": "TICKER", "id_value": "AAPL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `currency` | string | No | Optional ISO currency code filter (for example 'USD', 'EUR'). |
| `exch_code` | string | No | Optional two-letter exchange code filter (for example 'US', 'LN', 'GY'). |
| `id_type` | string | Yes | OpenFIGI identifier type (for example 'TICKER', 'ID_ISIN', 'ID_CUSIP', 'ID_SEDOL', 'ID_BB_GLOBAL'). |
| `id_value` | string | Yes | Identifier value to map (for example 'AAPL' or 'US0378331005'). |
| `market_sec_des` | string | No | Optional market sector description filter (for example 'Equity', 'Corp', 'Govt'). |
| `mic_code` | string | No | Optional ISO 10383 MIC code filter (for example 'XNAS'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "id_type": "TICKER",
  "id_value": "AAPL",
  "instruments": [
    {
      "composite_figi": "BBG000B9XRY4",
      "exch_code": "US",
      "figi": "BBG000B9XRY4",
      "market_sector": "Equity",
      "name": "APPLE INC",
      "security_description": "AAPL",
      "security_type": "Common Stock",
      "security_type2": "Common Stock",
      "share_class_figi": "BBG001S5N8V8",
      "ticker": "AAPL"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id_type` | The identifier type used for the query, such as TICKER or ID_ISIN. |
| `id_value` | The specific identifier value submitted in the request. |
| `instruments[].figi` | The unique, persistent twelve-character OpenFIGI assigned to the instrument's specific venue listing. |
| `instruments[].composite_figi` | The OpenFIGI identifier representing the security at the national or composite exchange level. |
| `instruments[].share_class_figi` | The OpenFIGI identifier assigned to the security's global equity share class across all listings. |
| `instruments[].ticker` | The trading symbol associated with the instrument. |
| `instruments[].name` | The registered legal or commercial name of the issuing entity. |
| `instruments[].exch_code` | The two-character exchange code where the specific instrument trades. |
| `instruments[].market_sector` | The high-level asset category or market sector, such as Equity or Corp. |
| `instruments[].security_type` | The detailed instrument classification, such as Common Stock. |

### Notes

- Commonly accepted values for `id_type` include `TICKER`, `ID_ISIN`, `ID_CUSIP`, `ID_SEDOL`, and `ID_BB_GLOBAL`.
- A single identifier like a ticker often returns multiple records across venues; pass optional filters like `exch_code`, `mic_code`, or `currency` to narrow the response.
- To find valid values for query parameters like market sectors or exchange codes, use [openfigi/list-mapping-values](list-mapping-values.md).
- If you only have partial names or text rather than a structured identifier, use [openfigi/search-instruments](search-instruments.md) instead.
- Data comes from Bloomberg OpenFIGI and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openfigi/map-identifier.json`](../../../catalog/models/openfigi/map-identifier.json) · Store page: https://www.sandbase.ai/model/openfigi/map-identifier
