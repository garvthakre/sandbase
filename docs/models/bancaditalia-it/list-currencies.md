# Banca d'Italia Supported Currencies API: pricing, parameters and code examples

`bancaditalia-it/list-currencies` · data API · Banca d'Italia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banca-d-italia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bancaditalia-it%2Flist-currencies#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To discover valid ISO currency codes supported by Banca d'Italia FX endpoints or check currency validity periods.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bancaditalia-it%2Flist-currencies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bancaditalia-it%2Flist-currencies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bancaditalia-it/list-currencies"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bancaditalia-it/list-currencies', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bancaditalia-it/list-currencies", {});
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
	result, err := c.Run(ctx, "bancaditalia-it/list-currencies", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bancaditalia-it/list-currencies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | Response language: 'en' (default) or 'it'.  |
| `query` | string |  | Optional case-insensitive substring filter on ISO code, currency name, or country name.  |
| `active_only` | boolean |  | When true, return only currencies with at least one currently active country entry (validity_end_date is null). Default false.  |

## Details

This API returns the full catalog of active and historical currencies tracked by Banca d'Italia's foreign exchange portal. It provides ISO 4217 codes, names, associated countries, and validity date ranges. All request parameters are optional, allowing you to filter by active status, search by text, or choose between English and Italian responses.

### Use cases

- Look up supported ISO currency codes before querying foreign exchange rates.
- Verify whether a specific currency code is currently active or retired.
- Search for currencies associated with a specific country or territory.
- Retrieve historical validity start and end dates for obsolete currencies like the Andorra Peseta.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bancaditalia-it/list-currencies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `active_only` | boolean | No | When true, return only currencies with at least one currently active country entry (validity_end_date is null). Default false. |
| `lang` | string | No | Response language: 'en' (default) or 'it'. |
| `query` | string | No | Optional case-insensitive substring filter on ISO code, currency name, or country name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 212,
  "currencies": [
    {
      "active": false,
      "countries": [
        {
          "country": "ANDORRA",
          "country_iso": "AD",
          "validity_end_date": "2003-10-31",
          "validity_start_date": "1999-02-01"
        }
      ],
      "iso_code": "ADP",
      "name": "Andorra Peseta"
    }
  ],
  "lang": "en",
  "total_records": 212
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of currency records returned in the current response. |
| `total_records` | The total number of currency records matching the criteria in the database. |
| `lang` | The language code used for currency and country names, either 'en' or 'it'. |
| `currencies[].iso_code` | The standard three-letter ISO 4217 currency code. |
| `currencies[].name` | The descriptive name of the currency in the requested language. |
| `currencies[].active` | Boolean flag indicating whether the currency currently has at least one active country entry. |
| `currencies[].countries[].country` | The name of the country or territory that uses or used the currency. |
| `currencies[].countries[].country_iso` | The two-letter ISO country code, or null if unassigned. |
| `currencies[].countries[].validity_start_date` | The date when the currency tracking began for this country in YYYY-MM-DD format. |
| `currencies[].countries[].validity_end_date` | The date when the currency tracking ceased for this country in YYYY-MM-DD format, or null if still active. |

### Notes

- Setting `active_only` to true excludes currencies where all associated country entries have a non-null `validity_end_date`.
- The `query` parameter performs a case-insensitive substring match across ISO codes, currency names, and country names.
- Use the returned ISO codes to query currency conversion figures in [bancaditalia-it/latest-exchange-rates](latest-exchange-rates.md) and [bancaditalia-it/exchange-rate-history](exchange-rate-history.md).
- Data comes from Banca d'Italia and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bancaditalia-it/list-currencies.json`](../../../catalog/models/bancaditalia-it/list-currencies.json) · Store page: https://www.sandbase.ai/model/bancaditalia-it/list-currencies
