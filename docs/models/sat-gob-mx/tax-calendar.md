# SAT Mexico Tax Calendar API: pricing, parameters and code examples

`sat-gob-mx/tax-calendar` · data API · SAT Mexico · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sat-mexico.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sat-gob-mx%2Ftax-calendar#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find filing deadlines (declaracion anual, pagos provisionales, DIOT, informativas) with their legal basis and periodicity.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sat-gob-mx%2Ftax-calendar#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sat-gob-mx%2Ftax-calendar#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sat-gob-mx/tax-calendar"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sat-gob-mx/tax-calendar', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sat-gob-mx/tax-calendar", {});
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
	result, err := c.Run(ctx, "sat-gob-mx/tax-calendar", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sat-gob-mx/tax-calendar` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to` | string |  | Keep events whose start_date is on or before this ISO date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `from` | string |  | Keep events whose start_date is on or after this ISO date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `query` | string |  | Case-insensitive substring of the event title.  |

## Details

This API retrieves official tax calendar events and deadlines published by Mexico's Tax Administration Service (SAT), including annual filings, provisional payments, and informative returns. It accepts optional date boundary filters and title search terms to narrow down results.

### Use cases

- Alert accounting teams about upcoming deadlines for electronic accounting submissions (contabilidad electrónica).
- Track quarterly and monthly tax reporting obligations for domestic or foreign entities.
- Validate the statutory legal basis and fiscal rules governing specific tax obligations.
- Build a local compliance dashboard that schedules tax filing deadlines within a specific date range.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sat-gob-mx/tax-calendar" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `from` | string | No | Keep events whose start_date is on or after this ISO date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `query` | string | No | Case-insensitive substring of the event title. |
| `to` | string | No | Keep events whose start_date is on or before this ISO date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 152,
  "country": "MX",
  "events": [
    {
      "end_date": "2025-01-06",
      "id": "290",
      "legal_basis": "Artículo 28 del Código Fiscal de la Federación; Reglas 2.8.1.5., 2.8.1.6. de la Resolución Miscelánea Fiscal vigente.",
      "periodicity": [],
      "start_date": "2025-01-06",
      "summary": "Envío mensual de información contable: Para personas morales, a más tardar en los tres primeros días del segundo mes posterior al mes que corresponde la info...",
      "timeliness": "- Vencimiento de obligación: Lunes 06/01/2025 Personas morales\n- Para cumplir con tu obligación, da clic aquí (http://www.sat.gob.mx/portal/public/tramites/c...",
      "title": "Envío de contabilidad electrónica mensual Personas morales"
    }
  ],
  "from": null,
  "language": "es",
  "observed_at_ms": 1798473529309,
  "query": null,
  "source_url": "https://www.sat.gob.mx/public/data/home/SATEV008.json",
  "to": null,
  "total": 152
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of tax calendar events returned in the current response. |
| `total` | The total number of available tax calendar events matching the query criteria. |
| `events[].id` | The unique numerical identifier for the tax calendar event as a string. |
| `events[].title` | The official name or headline of the tax obligation. |
| `events[].start_date` | The initial effective date or deadline for the obligation in YYYY-MM-DD format. |
| `events[].end_date` | The final date or deadline for the obligation in YYYY-MM-DD format. |
| `events[].legal_basis` | The statutory references, tax law articles, and administrative rules (RMF) establishing the requirement. |
| `events[].summary` | A detailed explanation of the obligation, taxpayer categories affected, and filing instructions. |
| `events[].timeliness` | Specific due date notes, taxpayer classifications, and destination links on the SAT portal. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the data was retrieved from the source. |

### Notes

- Filter dates using the `from` and `to` parameters with the ISO format `YYYY-MM-DD` to exclude records from overlapping tax years.
- The `query` parameter performs a case-insensitive substring search matching against the event `title`.
- You can cross-reference filing regulations and fiscal frameworks using the [sat-gob-mx/normatividad](normatividad.md) API.
- Data comes from SAT Mexico and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sat-gob-mx/tax-calendar.json`](../../../catalog/models/sat-gob-mx/tax-calendar.json) · Store page: https://www.sandbase.ai/model/sat-gob-mx/tax-calendar
