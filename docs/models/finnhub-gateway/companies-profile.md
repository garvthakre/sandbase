# Finnhub Companies Profile API: pricing, parameters and code examples

`finnhub-gateway/companies-profile` · data API · Finnhub · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/finnhub.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=finnhub-gateway%2Fcompanies-profile#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read one listed company's name, exchange, country, currency, IPO date, market capitalization, shares outstanding, website, logo, and Finnhub industry by ticker.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=finnhub-gateway%2Fcompanies-profile#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=finnhub-gateway%2Fcompanies-profile#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

Replace `<symbol>` with your own values before running any example. Keep the surrounding JSON structure.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "finnhub-gateway/companies-profile", "symbol": "<symbol>"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('finnhub-gateway/companies-profile', {'symbol': '<symbol>'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("finnhub-gateway/companies-profile", {
  "symbol": "<symbol>"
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
	result, err := c.Run(ctx, "finnhub-gateway/companies-profile", sandbase.Params{
		"symbol": "<symbol>",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/finnhub-gateway/companies-profile` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `symbol` | string | yes | Ticker, such as AAPL. One symbol per call.  |

## Details

One profile. An unknown symbol returns an empty object, which is still billed. An HTTP error costs nothing.

### When to use

Read one listed company's name, exchange, country, currency, IPO date, market capitalization, shares outstanding, website, logo, and Finnhub industry by ticker. 5 credits per successful call, including an unknown symbol that returns an empty object. Use symbols/search first when only the company name is known.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/finnhub-gateway/companies-profile" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "<symbol>"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `symbol` | string | Yes | Ticker, such as AAPL. One symbol per call. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "name": "<name>",
  "ticker": "<ticker>",
  "exchange": "<exchange>",
  "country": "<country>",
  "currency": "<currency>",
  "ipo": "<ipo>",
  "marketCapitalization": 0,
  "shareOutstanding": 0,
  "finnhubIndustry": "<finnhubIndustry>",
  "weburl": "<weburl>",
  "logo": "<logo>",
  "phone": "<phone>"
}
```

### Notes

- Data comes from Finnhub and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/finnhub-gateway/companies-profile.json`](../../../catalog/models/finnhub-gateway/companies-profile.json) · Store page: https://www.sandbase.ai/model/finnhub-gateway/companies-profile
