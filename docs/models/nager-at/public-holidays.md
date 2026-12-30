# Nager.Date Public Holidays Public Holidays API: pricing, parameters and code examples

`nager-at/public-holidays` · data API · Nager.Date Public Holidays · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nager-date-public-holidays.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nager-at%2Fpublic-holidays#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use to get all national and regional public holidays for a country in a specific year.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nager-at%2Fpublic-holidays#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nager-at%2Fpublic-holidays#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nager-at/public-holidays", "country_code": "US", "year": 2024}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nager-at/public-holidays', {'country_code': 'US', 'year': 2024})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nager-at/public-holidays", {
  "country_code": "US",
  "year": 2024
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
	result, err := c.Run(ctx, "nager-at/public-holidays", sandbase.Params{
		"country_code": "US",
		"year": 2024,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nager-at/public-holidays` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number | yes | 4-digit Gregorian year.  |
| `country_code` | string | yes | 2-letter ISO 3166-1 alpha-2 country code (e.g. 'US', 'DE'). Pattern: ^[A-Za-z]{2}$.  |

## Details

This API returns a list of official national and regional public holidays for a designated country and year. It requires a two-letter ISO 3166-1 alpha-2 country code and a four-digit Gregorian year. The response includes holiday names, local designations, observation dates, and whether the holiday applies nationwide or to specific regions.

### Use cases

- Populate regional and national holiday schedules in enterprise HR and workforce management software.
- Adjust delivery estimates and shipping schedules in e-commerce platforms based on non-working days.
- Prevent automated payroll runs or financial settlements from occurring on bank holidays.
- Display localized holiday markers on user calendars in scheduling applications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nager-at/public-holidays" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"country_code": "US", "year": 2024}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country_code` | string | Yes | 2-letter ISO 3166-1 alpha-2 country code (e.g. 'US', 'DE'). Pattern: ^[A-Za-z]{2}$. |
| `year` | number | Yes | 4-digit Gregorian year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country_code": "US",
  "holidays": [
    {
      "counties": null,
      "country_code": "US",
      "date": "2024-01-01",
      "global": true,
      "launch_year": null,
      "local_name": "New Year's Day",
      "name": "New Year's Day",
      "types": [
        "Public"
      ]
    }
  ],
  "year": 2024
}
```

### Response fields

| Field | Meaning |
|---|---|
| `country_code` | The two-letter ISO 3166-1 alpha-2 country code queried in the request. |
| `year` | The four-digit Gregorian year queried in the request. |
| `holidays[].date` | The date of the holiday formatted as YYYY-MM-DD. |
| `holidays[].local_name` | The name of the holiday in the official local language of the country. |
| `holidays[].name` | The English name of the holiday. |
| `holidays[].country_code` | The two-letter ISO 3166-1 alpha-2 country code for the holiday entry. |
| `holidays[].global` | A boolean indicating whether the holiday is celebrated nationwide (true) or only in specific regions (false). |
| `holidays[].counties[]` | An array of regional subdivision codes where the holiday is observed, or null if the holiday is nationwide. |
| `holidays[].types[]` | Classifications of the holiday, such as 'Public', 'Bank', or 'Observance'. |
| `holidays[].launch_year` | The year the holiday was officially established, or null if unrecorded. |

### Notes

- The country_code parameter must be a 2-letter ISO 3166-1 alpha-2 string; check supported destinations using [nager-at/available-countries](available-countries.md).
- All dates are returned in standard ISO 8601 calendar format (YYYY-MM-DD).
- When a holiday is not nationwide (global is false), regional boundaries are identified by subdivision codes in the counties array.
- To analyze consecutive holiday breaks and extended time off, see [nager-at/long-weekends](long-weekends.md).
- Data comes from Nager.Date Public Holidays and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nager-at/public-holidays.json`](../../../catalog/models/nager-at/public-holidays.json) · Store page: https://www.sandbase.ai/model/nager-at/public-holidays
