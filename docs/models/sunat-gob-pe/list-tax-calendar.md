# SUNAT Peru Tax & Customs List Tax Calendar API: pricing, parameters and code examples

`sunat-gob-pe/list-tax-calendar` · data API · SUNAT Peru Tax & Customs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sunat-peru-tax-customs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sunat-gob-pe%2Flist-tax-calendar#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking official monthly Peruvian tax declaration due dates (Cronograma de Obligaciones Mensuales) by RUC digit.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sunat-gob-pe%2Flist-tax-calendar#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sunat-gob-pe%2Flist-tax-calendar#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sunat-gob-pe/list-tax-calendar"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sunat-gob-pe/list-tax-calendar', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sunat-gob-pe/list-tax-calendar", {});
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
	result, err := c.Run(ctx, "sunat-gob-pe/list-tax-calendar", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sunat-gob-pe/list-tax-calendar` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Tax calendar year (default 2026).  |

## Details

This API returns SUNAT's official monthly tax filing deadline schedule (Cronograma de Obligaciones Mensuales) broken down by the final digit of a taxpayer's RUC. It takes an optional four-digit year parameter, defaulting to 2026 if not specified.

### Use cases

- Automating tax compliance notifications and calendar reminders based on a business's RUC ending digit.
- Integrating official monthly tax filing deadlines into Peruvian accounting and payroll software.
- Checking extended filing deadlines for businesses certified under the Good Taxpayers (Buenos Contribuyentes) regime.
- Validating historical or upcoming annual tax filing schedules against official SUNAT records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sunat-gob-pe/list-tax-calendar" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `year` | number | No | Tax calendar year (default 2026). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "periods": [
    {
      "digit_0": "16 Feb",
      "digit_1": "17 Feb",
      "digits_2_3": "18 Feb",
      "digits_4_5": "19 Feb",
      "digits_6_7": "20 Feb",
      "digits_8_9": "23 Feb",
      "good_taxpayers": "24 Feb",
      "period": "Ene-2026"
    }
  ],
  "total": 12,
  "url": "https://www.sunat.gob.pe/orientacion/cronogramas/2026/cObligacionMensual2026.html",
  "year": 2026
}
```

### Response fields

| Field | Meaning |
|---|---|
| `year` | The calendar year for which the monthly tax schedule applies. |
| `total` | Total count of tax periods included in the response, typically 12 for a standard annual schedule. |
| `url` | The official SUNAT web page URL where the source calendar for the requested year is published. |
| `periods[].period` | The tax period formatted as an abbreviated Spanish month and four-digit year (e.g., 'Ene-2026'). |
| `periods[].digit_0` | Filing deadline for taxpayers whose RUC ends in 0, formatted as day and abbreviated Spanish month. |
| `periods[].digit_1` | Filing deadline for taxpayers whose RUC ends in 1, formatted as day and abbreviated Spanish month. |
| `periods[].digits_2_3` | Filing deadline for taxpayers whose RUC ends in 2 or 3, formatted as day and abbreviated Spanish month. |
| `periods[].digits_8_9` | Filing deadline for taxpayers whose RUC ends in 8 or 9, formatted as day and abbreviated Spanish month. |
| `periods[].good_taxpayers` | Extended filing deadline for taxpayers certified under SUNAT's Good Taxpayers (Buenos Contribuyentes) status. |

### Notes

- The `year` parameter takes a numeric four-digit year; if omitted, the API defaults to the current operational calendar year (2026).
- Filing dates in `periods[]` are strings containing the day and Spanish month abbreviation (e.g., '16 Feb') without the year.
- For related Peruvian tax parameters, use [sunat-gob-pe/list-uit-values](list-uit-values.md) to check annual tax unit (UIT) thresholds.
- Data comes from SUNAT Peru Tax & Customs and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sunat-gob-pe/list-tax-calendar.json`](../../../catalog/models/sunat-gob-pe/list-tax-calendar.json) · Store page: https://www.sandbase.ai/model/sunat-gob-pe/list-tax-calendar
