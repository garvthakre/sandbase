# Marketstack Tickers Detail API: pricing, parameters and code examples

`marketstack/tickers-detail` · data API · Marketstack · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/marketstack.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=marketstack%2Ftickers-detail#inspect)

**Price:** variable (reference: $0.2) · **Modes:** sync

Read the company profile behind one ticker: sector, industry, employees, IPO date, key executives, addresses, website, and the exchanges it lists on.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.2)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=marketstack%2Ftickers-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=marketstack%2Ftickers-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "marketstack/tickers-detail", "ticker": "AAPL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('marketstack/tickers-detail', {'ticker': 'AAPL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("marketstack/tickers-detail", {
  "ticker": "AAPL"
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
	result, err := c.Run(ctx, "marketstack/tickers-detail", sandbase.Params{
		"ticker": "AAPL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/marketstack/tickers-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ticker` | string | yes | One ticker, such as AAPL. A comma-separated list is not accepted.  |

## Details

This endpoint returns detailed corporate profile data for a single equity ticker. It requires one ticker symbol as an input parameter. The response includes company descriptions, industry classifications, executive listings, physical addresses, and associated stock exchange listings.

### Use cases

- Display company background, industry classification, and leadership rosters on asset profile pages.
- Retrieve corporate office addresses and phone numbers for investor compliance and verification records.
- Track historical corporate name changes alongside active exchange trading venues.
- Populate internal equity catalogs with standardized sector metadata and employee headcounts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/marketstack/tickers-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ticker": "AAPL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ticker` | string | Yes | One ticker, such as AAPL. A comma-separated list is not accepted. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "about": "Apple Inc. designs, manufactures, and markets smartphones, personal computers, tablets, wearables, and accessories worldwide. The company offers iPhone, a li...",
    "address": {
      "city": "CUPERTINO",
      "postal_code": "95014",
      "stateOrCountry": "CA",
      "state_or_country_description": "CA",
      "street1": "ONE APPLE PARK WAY",
      "street2": ""
    },
    "date_founded": null,
    "end_fiscal": "0930",
    "exchange_code": "NMS",
    "full_time_employees": "164000",
    "incorporation": "CA",
    "incorporation_description": "CA",
    "industry": "Consumer Electronics",
    "ipo_date": null,
    "item_type": "equity",
    "key_executives": [
      {
        "birth_year": "1974",
        "exercised": "",
        "function": "Vice President of Corporate Development",
        "name": "Mr. Adrian  Perica",
        "salary": ""
      }
    ],
    "mission": null,
    "name": "Apple Inc.",
    "phone": "(408) 996-1010",
    "post_address": {
      "city": "CUPERTINO",
      "postal_code": "95014",
      "stateOrCountry": "CA",
      "state_or_country_description": "CA",
      "street1": "ONE APPLE PARK WAY",
      "street2": ""
    },
    "previous_names": [
      {
        "from": "2007-01-10",
        "name": "APPLE INC"
      }
    ],
    "reporting_currency": null,
    "sector": "Technology",
    "start_fiscal": null,
    "stock_exchanges": [
      {
        "acronym1": "IEX",
        "alpha2_code": "US",
        "city": "New York",
        "country": "USA",
        "exchange_mic": "IEXG",
        "exchange_name": "Investors Exchange",
        "website": "www.iextrading.com"
      }
    ],
    "ticker": "AAPL",
    "vision": null,
    "website": "https://www.apple.com"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.about` | A text summary describing the company's primary business operations, products, and services. |
| `data.sector` | The broad macroeconomic sector classification for the company. |
| `data.industry` | The specific industry category the company belongs to. |
| `data.full_time_employees` | The total reported count of full-time workers, returned as a numeric string. |
| `data.key_executives[].name` | The full name and title prefix of a reported corporate officer or executive. |
| `data.key_executives[].function` | The official corporate role or job title held by the executive. |
| `data.previous_names[].name` | A past registered legal name of the entity. |
| `data.stock_exchanges[].exchange_mic` | The four-character ISO 10383 Market Identifier Code (MIC) for an exchange where the entity trades. |
| `data.address.street1` | The primary street line of the company's principal executive office. |

### Notes

- The ticker parameter accepts only a single symbol per call; comma-separated lists are not supported.
- Fields such as date_founded, ipo_date, and executive salary figures may be null or empty strings depending on filing availability.
- If you only have a company name rather than a symbol, identify the ticker first using [marketstack/tickers-search](tickers-search.md).
- Data comes from Marketstack and is returned as the source publishes it.

### Pricing

$0.2 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/marketstack/tickers-detail.json`](../../../catalog/models/marketstack/tickers-detail.json) · Store page: https://www.sandbase.ai/model/marketstack/tickers-detail
