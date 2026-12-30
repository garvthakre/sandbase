# Nager.Date Public Holidays Long Weekends API: pricing, parameters and code examples

`nager-at/long-weekends` · data API · Nager.Date Public Holidays · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nager-date-public-holidays.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nager-at%2Flong-weekends#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use to plan travel or schedules around multi-day holiday weekends in a country.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nager-at%2Flong-weekends#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nager-at%2Flong-weekends#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nager-at/long-weekends", "country_code": "AD", "year": 1975}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nager-at/long-weekends', {'country_code': 'AD', 'year': 1975})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nager-at/long-weekends", {
  "country_code": "AD",
  "year": 1975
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
	result, err := c.Run(ctx, "nager-at/long-weekends", sandbase.Params{
		"country_code": "AD",
		"year": 1975,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nager-at/long-weekends` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number | yes | 4-digit Gregorian year.  |
| `country_code` | string | yes | 2-letter ISO 3166-1 alpha-2 country code (e.g. 'US', 'DE'). Pattern: ^[A-Za-z]{2}$.  |

## Details

This API returns a list of multi-day long weekend periods for a specified country and year, including whether extra bridge days are required. It accepts a two-letter ISO 3166-1 alpha-2 country code and a four-digit Gregorian year.

### Use cases

- Highlight optimal travel dates and holiday packages in vacation booking platforms.
- Recommend strategic paid time-off days in employee leave management software.
- Plan delivery schedules and operational shifts around consecutive non-working days.
- Trigger promotional marketing campaigns ahead of local three- or four-day holiday weekends.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nager-at/long-weekends" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"country_code": "AD", "year": 1975}'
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
  "country_code": "AD",
  "long_weekends": [
    {
      "bridge_days": [],
      "day_count": 3,
      "end_date": "1975-01-06",
      "need_bridge_day": false,
      "start_date": "1975-01-04"
    }
  ],
  "year": 1975
}
```

### Response fields

| Field | Meaning |
|---|---|
| `country_code` | The two-letter ISO 3166-1 alpha-2 country code of the query. |
| `year` | The four-digit Gregorian calendar year of the query. |
| `long_weekends` | A list of long weekend spans identified for the specified country and year. |
| `long_weekends[].start_date` | The start date of the long weekend in ISO 8601 YYYY-MM-DD format. |
| `long_weekends[].end_date` | The end date of the long weekend in ISO 8601 YYYY-MM-DD format. |
| `long_weekends[].day_count` | The total number of consecutive days off in the long weekend period. |
| `long_weekends[].need_bridge_day` | A boolean indicating whether taking an intermediate bridge day off is required to create the long weekend. |
| `long_weekends[].bridge_days` | An array of date strings in YYYY-MM-DD format representing the specific days that need to be taken off to connect the weekend. |

### Notes

- Input country codes must be valid 2-letter ISO 3166-1 alpha-2 codes, which can be looked up using [nager-at/available-countries](available-countries.md).
- To view individual statutory public holidays rather than aggregated weekend intervals, use [nager-at/public-holidays](public-holidays.md).
- When `need_bridge_day` is false, `bridge_days` returns an empty array.
- Data comes from Nager.Date Public Holidays and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nager-at/long-weekends.json`](../../../catalog/models/nager-at/long-weekends.json) · Store page: https://www.sandbase.ai/model/nager-at/long-weekends
