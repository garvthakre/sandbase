# Banco de México SIE statistics Policy Announcements API: pricing, parameters and code examples

`banxico-org-mx/policy-announcements` · data API · Banco de México SIE statistics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banco-de-m-xico-sie-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=banxico-org-mx%2Fpolicy-announcements#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When Banxico's Board decided, what it decided and the statement text link; pair with target_rate for the levels in force.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=banxico-org-mx%2Fpolicy-announcements#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=banxico-org-mx%2Fpolicy-announcements#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "banxico-org-mx/policy-announcements"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('banxico-org-mx/policy-announcements', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("banxico-org-mx/policy-announcements", {});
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
	result, err := c.Run(ctx, "banxico-org-mx/policy-announcements", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/banxico-org-mx/policy-announcements` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Return only the newest N announcements (of the window, when dates are given). Default 20 without dates; the whole window with dates.  |
| `end_date` | string |  | Last announcement date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `start_date` | string |  | First announcement date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns Banco de México's monetary policy decision announcements from 2000 to the present, ordered from newest to oldest. Each record includes the decision date, headline, direct link to the statement PDF, and parsed rate adjustments for target rate decisions from 2008 onward. Requests can filter by date range or limit the number of returned records.

### Use cases

- Tracking historical Banco de México target rate decisions and basis point changes.
- Retrieving direct URLs to official monetary policy statement PDFs for textual analysis.
- Correlating market volatility and exchange rate shifts against exact policy release dates.
- Monitoring recent board announcements to detect rate holds, cuts, or hikes programmatically.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/banxico-org-mx/policy-announcements" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `end_date` | string | No | Last announcement date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Return only the newest N announcements (of the window, when dates are given). Default 20 without dates; the whole window with dates. |
| `start_date` | string | No | First announcement date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "announcements": [
    {
      "change_bp": 0,
      "date": "2026-12-17",
      "decision": "hold",
      "instrument": "target_rate",
      "pdf_url": "https://www.banxico.org.mx/publicaciones-y-prensa/anuncios-de-las-decisiones-de-politica-monetaria/{14AC4FB4-390E-3B0C-BA3D-C035E78959FF}.pdf",
      "rate": 6.25,
      "title": "El objetivo para la Tasa de Interés Interbancaria a 1 día (tasa objetivo) se mantiene sin cambio en 6.25 por ciento"
    }
  ],
  "attribution": "Fuente: Banco de México",
  "count": 20,
  "end_date": null,
  "limit": 20,
  "observed_at_ms": 1798474951829,
  "start_date": null,
  "url": "https://www.banxico.org.mx/publicaciones-y-prensa/anuncios-de-las-decisiones-de-politica-monetaria/anuncios-politica-monetaria-t.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `announcements[]` | List of monetary policy announcement records ordered newest first. |
| `announcements[].date` | Announcement release date in YYYY-MM-DD format. |
| `announcements[].decision` | The policy action taken ('hold', 'decrease', or 'increase'), or null for pre-2008 announcements. |
| `announcements[].change_bp` | The change in the target interest rate expressed in basis points. |
| `announcements[].rate` | The target interest rate percentage mentioned in the title when rates are held, or null for rate adjustments. |
| `announcements[].title` | The official announcement headline in Spanish as published by Banco de México. |
| `announcements[].pdf_url` | Direct URL to the official full policy decision statement in PDF format. |
| `count` | The number of announcement records returned in the response. |

### Notes

- Dates for start_date and end_date must be formatted as YYYY-MM-DD.
- When dates are omitted, the API defaults to returning the newest 20 announcements, unless restricted by limit.
- If a date window contains no scheduled monetary policy meetings, the announcements array returns empty.
- To view the daily interest rate levels currently in force alongside announcements, see [banxico-org-mx/target-rate](target-rate.md).
- Data comes from Banco de México SIE statistics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/banxico-org-mx/policy-announcements.json`](../../../catalog/models/banxico-org-mx/policy-announcements.json) · Store page: https://www.sandbase.ai/model/banxico-org-mx/policy-announcements
