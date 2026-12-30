# Valyu Crypto Search API: pricing, parameters and code examples

`valyu/crypto-search` · data API · Valyu · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/valyu.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=valyu%2Fcrypto-search#inspect)

**Price:** variable (reference: $0.12) · **Modes:** sync

Find cryptocurrency price and market data in natural language.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.12)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Fcrypto-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Fcrypto-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "valyu/crypto-search", "query": "Bitcoin BTC price"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('valyu/crypto-search', {'query': 'Bitcoin BTC price'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("valyu/crypto-search", {
  "query": "Bitcoin BTC price"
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
	result, err := c.Run(ctx, "valyu/crypto-search", sandbase.Params{
		"query": "Bitcoin BTC price",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/valyu/crypto-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Natural-language search, such as "Bitcoin BTC price".  |
| `max_num_results` | number |  | How many results to return, 1 to 10. Default 5. The price is the same for any count.  |

## Details

The Valyu Crypto Search API returns cryptocurrency prices and market records matched by natural-language search. It requires a text query and accepts an optional parameter to limit the number of returned records. Results include structured or markdown content, asset metadata, timestamps, and relevance scores.

### Use cases

- Looking up current and historical cryptocurrency prices using plain-text queries.
- Integrating crypto exchange rates like BTC/USD into trading bots and financial dashboards.
- Providing accurate cryptocurrency market data to conversational AI assistants.
- Tracking digital asset prices alongside traditional market assets in portfolio management apps.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/valyu/crypto-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Bitcoin BTC price"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Natural-language search, such as "Bitcoin BTC price". |
| `max_num_results` | number | No | How many results to return, 1 to 10. Default 5. The price is the same for any count. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "query": "Bitcoin BTC price",
  "results": [
    {
      "content": 48348.5,
      "data_type": "structured",
      "id": "valyu/valyu-crypto:c303255e",
      "image_url": null,
      "length": 7,
      "metadata": {
        "name": "Bitcoin",
        "ticker": "BTC/USD",
        "timestamp": "2026-12-28 16:24"
      },
      "relevance_score": 0.97,
      "source": "valyu/valyu-crypto",
      "source_type": "data",
      "title": "Current price of BTC/USD",
      "url": "https://platform.valyu.ai/data-sources/valyu/valyu-crypto/characteristics"
    }
  ],
  "results_by_source": {
    "proprietary": 1,
    "web": 0
  },
  "total_characters": 7
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The natural-language search query submitted in the request. |
| `results[].content` | The primary market data payload, such as a numerical price or markdown text. |
| `results[].metadata.name` | The common name of the cryptocurrency asset. |
| `results[].metadata.ticker` | The trading pair symbol for the asset, such as BTC/USD. |
| `results[].metadata.timestamp` | The date and time of the record in YYYY-MM-DD HH:MM format. |
| `results[].relevance_score` | A decimal value reflecting how closely the record matches the search query. |
| `results[].title` | A descriptive title identifying the metric or asset record. |
| `results_by_source.proprietary` | The count of returned records retrieved from proprietary databases. |
| `total_characters` | The combined character length across all returned result content. |

### Notes

- The max_num_results parameter accepts integer values from 1 to 10 and defaults to 5.
- Text content within results is truncated to a maximum of 25,000 characters per item.
- For traditional foreign exchange or equity data, use [valyu/forex-search](forex-search.md) or [valyu/stocks-search](stocks-search.md).
- Data comes from Valyu and is returned as the source publishes it.

### Pricing

$0.12 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/valyu/crypto-search.json`](../../../catalog/models/valyu/crypto-search.json) · Store page: https://www.sandbase.ai/model/valyu/crypto-search
