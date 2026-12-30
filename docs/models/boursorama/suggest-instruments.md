# Boursorama Suggest Instruments API: pricing, parameters and code examples

`boursorama/suggest-instruments` · data API · Boursorama · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/boursorama.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boursorama%2Fsuggest-instruments#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve an ISIN to a symbol and learn whether BoursoBank customers can trade it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boursorama%2Fsuggest-instruments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boursorama%2Fsuggest-instruments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boursorama/suggest-instruments", "query": "credit agricole"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boursorama/suggest-instruments', {'query': 'credit agricole'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boursorama/suggest-instruments", {
  "query": "credit agricole"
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
	result, err := c.Run(ctx, "boursorama/suggest-instruments", sandbase.Params{
		"query": "credit agricole",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/boursorama/suggest-instruments` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | ISIN, ticker or name.  |

## Details

This API provides instrument lookup suggestions based on a search term, such as an ISIN, ticker, or company name. It returns matching financial instruments along with basic trading details, current price text, and BoursoBank execution availability. A single `query` string parameter is required.

### Use cases

- Resolving an ISIN or ticker to an internal Boursorama symbol for downstream market data calls.
- Checking whether a specific security can be actively traded through BoursoBank.
- Powering search autocomplete fields for European equities, funds, and bonds.
- Quickly extracting display prices and daily variation text for top instrument matches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boursorama/suggest-instruments" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "credit agricole"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | ISIN, ticker or name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "non_tradable_count": 6,
  "observed_at_ms": 1798474676595,
  "query": "credit agricole",
  "results": [
    {
      "boursobank_tradable": true,
      "category": "Action",
      "market": "Euronext Paris",
      "name": "CREDIT AGRICOLE SA",
      "price_text": "15,820 €",
      "symbol": "1rPACA",
      "ticker": "ACA",
      "url": "https://www.boursorama.com/cours/1rPACA/",
      "variation_text": "0,64 %"
    }
  ],
  "source_url": "https://www.boursorama.com/recherche/ajax?query=credit+agricole",
  "tradable_count": 3
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The search term supplied in the request. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the query was executed. |
| `tradable_count` | The count of returned instruments that can be traded through BoursoBank. |
| `non_tradable_count` | The count of returned instruments that cannot be traded through BoursoBank. |
| `results[].symbol` | The unique Boursorama instrument symbol, commonly used as an identifier in quote and history endpoints. |
| `results[].ticker` | The market ticker code or local security identifier. |
| `results[].name` | The full name or title of the financial instrument. |
| `results[].category` | The instrument asset class, such as Action for equities or BND for bonds. |
| `results[].boursobank_tradable` | A boolean indicating whether BoursoBank account holders can trade the security. |
| `results[].price_text` | The formatted current price string, including currency symbols or percentage indicators. |

### Notes

- Query strings match best against exact ISINs, official exchange tickers, or precise instrument names.
- This endpoint does not offer pagination; use [boursorama/search-instruments](search-instruments.md) for multi-page, filtered catalog searches.
- Identifiers returned in `results[].symbol` can be passed to [boursorama/get-quote](get-quote.md) for complete market quotes.
- Data comes from Boursorama and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boursorama/suggest-instruments.json`](../../../catalog/models/boursorama/suggest-instruments.json) · Store page: https://www.sandbase.ai/model/boursorama/suggest-instruments
