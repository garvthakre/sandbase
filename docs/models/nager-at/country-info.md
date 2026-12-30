# Nager.Date Public Holidays Country Info API: pricing, parameters and code examples

`nager-at/country-info` · data API · Nager.Date Public Holidays · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nager-date-public-holidays.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nager-at%2Fcountry-info#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use to look up official country metadata and neighboring countries.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nager-at%2Fcountry-info#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nager-at%2Fcountry-info#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nager-at/country-info", "country_code": "AD"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nager-at/country-info', {'country_code': 'AD'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nager-at/country-info", {
  "country_code": "AD"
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
	result, err := c.Run(ctx, "nager-at/country-info", sandbase.Params{
		"country_code": "AD",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nager-at/country-info` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `country_code` | string | yes | 2-letter ISO 3166-1 alpha-2 country code (e.g. 'US', 'DE'). Pattern: ^[A-Za-z]{2}$.  |

## Details

This API returns geographic and naming metadata for a country, including its common name, official name, region, and bordering nations. It requires a single two-letter ISO 3166-1 alpha-2 country code as input.

### Use cases

- Resolving two-letter country codes into standardized common and official names for UI display.
- Identifying neighboring nations to analyze regional travel or cross-border logistics.
- Classifying countries into continental or geographical regions for reporting dashboards.
- Populating adjacent country selections dynamically based on a primary country selection.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nager-at/country-info" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"country_code": "AD"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country_code` | string | Yes | 2-letter ISO 3166-1 alpha-2 country code (e.g. 'US', 'DE'). Pattern: ^[A-Za-z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "borders": [
    {
      "common_name": "France",
      "country_code": "FR",
      "official_name": "French Republic",
      "region": "Europe"
    }
  ],
  "common_name": "Andorra",
  "country_code": "AD",
  "official_name": "Principality of Andorra",
  "region": "Europe"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `common_name` | The standard, everyday name of the requested country. |
| `official_name` | The formal, legal title of the requested country. |
| `country_code` | The two-letter ISO 3166-1 alpha-2 code representing the requested country. |
| `region` | The continent or geographic region where the country is located. |
| `borders[]` | List of nations that share a land border with the requested country. |
| `borders[].common_name` | The standard, everyday name of the bordering country. |
| `borders[].official_name` | The formal, legal title of the bordering country. |
| `borders[].country_code` | The two-letter ISO 3166-1 alpha-2 code of the bordering country. |
| `borders[].region` | The continent or geographic region of the bordering country. |

### Notes

- The input country code must match the two-letter format defined by ISO 3166-1 alpha-2.
- Island nations and territories without land borders return an empty array for borders.
- You can retrieve a complete list of valid codes using the [nager-at/available-countries](available-countries.md) API.
- To retrieve regional calendar events for the country or its neighbors, use the [nager-at/public-holidays](public-holidays.md) API.
- Data comes from Nager.Date Public Holidays and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nager-at/country-info.json`](../../../catalog/models/nager-at/country-info.json) · Store page: https://www.sandbase.ai/model/nager-at/country-info
