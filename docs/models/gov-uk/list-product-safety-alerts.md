# GOV.UK List Product Safety Alerts API: pricing, parameters and code examples

`gov-uk/list-product-safety-alerts` · data API · GOV.UK · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gov-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gov-uk%2Flist-product-safety-alerts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find UK product safety alerts, reports, and recalls filtered by keyword, product category, risk level, alert type, and date range.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gov-uk%2Flist-product-safety-alerts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gov-uk%2Flist-product-safety-alerts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gov-uk/list-product-safety-alerts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gov-uk/list-product-safety-alerts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gov-uk/list-product-safety-alerts", {});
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
	result, err := c.Run(ctx, "gov-uk/list-product-safety-alerts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gov-uk/list-product-safety-alerts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Words to match, e.g. a brand, product or hazard.  |
| `to` | string |  | Latest alert date, YYYY-MM-DD (inclusive). Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `from` | string |  | Earliest alert date, YYYY-MM-DD (inclusive). Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `limit` | number |  | Results per page, 1 to 50 (default 10).  |
| `cursor` | string |  | next_cursor from an earlier call (a result offset). Pattern: ^[0-9]+$.  |
| `category` | string |  | Product category slug, e.g. toys, electrical-appliances-equipment, childcare-articles-childrens-equipment, cosmetics, lighting-products, machinery. Pattern: ^[a-z0-9-]+$.  |
| `alert_type` | string |  | Notice type.  |
| `risk_level` | string |  | Risk level the notice states.  |

## Details

Returns product safety alerts, reports, and recalls published by the UK Office for Product Safety and Standards, ordered newest first. It accepts optional filter parameters including search keywords, product category, alert type, risk level, and date ranges.

### Use cases

- Check if a specific brand or product model has an active safety alert or recall in the UK.
- Monitor serious-risk safety reports for specific product categories like toys or electrical equipment.
- Retrieve UK consumer recalls and corrective measures published within a specific date window.
- Extract official Product Safety Database (PSD) reference numbers for regulatory compliance records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gov-uk/list-product-safety-alerts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `alert_type` | string | No | Notice type. |
| `category` | string | No | Product category slug, e.g. toys, electrical-appliances-equipment, childcare-articles-childrens-equipment, cosmetics, lighting-products, machinery. Pattern: ^[a-z0-9-]+$. |
| `cursor` | string | No | next_cursor from an earlier call (a result offset). Pattern: ^[0-9]+$. |
| `from` | string | No | Earliest alert date, YYYY-MM-DD (inclusive). Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `limit` | number | No | Results per page, 1 to 50 (default 10). |
| `q` | string | No | Words to match, e.g. a brand, product or hazard. |
| `risk_level` | string | No | Risk level the notice states. |
| `to` | string | No | Latest alert date, YYYY-MM-DD (inclusive). Pattern: ^\d{4}-\d{2}-\d{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "alerts": [
    {
      "alert_date": "2026-12-24",
      "alert_type": "product-safety-report",
      "category": "electrical-appliances-equipment",
      "description": "Product Safety Report for JAMES In-Home Locators presenting a risk of fire.",
      "measure_types": [
        "warning-consumers-of-risks"
      ],
      "path": "/product-safety-alerts-reports-recalls/product-safety-report-james-in-home-locators-2612-0229",
      "published_at": "2026-12-24T12:03:22Z",
      "rank": 1,
      "reference": "2612-0229",
      "risk_level": "not-provided",
      "title": "Product Safety Report: JAMES In-Home Locators (2612-0229)",
      "url": "https://www.gov.uk/product-safety-alerts-reports-recalls/product-safety-report-james-in-home-locators-2612-0229"
    }
  ],
  "count": 10,
  "licence": "Open Government Licence v3.0 (most GOV.UK content; a page names any exception): https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/",
  "next_cursor": "10",
  "observed_at_ms": 1798437484215,
  "query": {
    "alert_type": null,
    "category": null,
    "from": null,
    "limit": 10,
    "offset": 0,
    "q": null,
    "risk_level": null,
    "to": null
  },
  "source_url": "https://www.gov.uk/api/search.json",
  "total": 3929
}
```

### Response fields

| Field | Meaning |
|---|---|
| `alerts[].title` | The headline of the notice, usually containing the product name and reference number. |
| `alerts[].reference` | The Product Safety Database (PSD) notification identifier, such as 2612-0229. |
| `alerts[].alert_type` | The category of alert, such as product-recall, product-safety-report, or product-safety-alert. |
| `alerts[].risk_level` | The assessed severity of the hazard, such as serious, high, medium, low, or not-provided. |
| `alerts[].category` | The slug for the product category, such as electrical-appliances-equipment or machinery. |
| `alerts[].measure_types[]` | Corrective actions enforced or taken, such as destruction-of-the-product or modification-programme. |
| `alerts[].alert_date` | The date assigned to the alert in YYYY-MM-DD format. |
| `alerts[].path` | The relative site path for the alert's full details page. |
| `total` | Total number of safety notices matching the supplied query filters. |
| `next_cursor` | Numeric offset string to pass as the cursor parameter to retrieve the next set of results. |

### Notes

- Date filters `from` and `to` require YYYY-MM-DD format.
- Results paginate using the `cursor` parameter; provide the `next_cursor` value from the previous response alongside a `limit` between 1 and 50.
- To retrieve comprehensive product data including barcodes, batch numbers, and image attachments, pass `alerts[].path` to [gov-uk/get-page](get-page.md).
- Data comes from GOV.UK and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gov-uk/list-product-safety-alerts.json`](../../../catalog/models/gov-uk/list-product-safety-alerts.json) · Store page: https://www.sandbase.ai/model/gov-uk/list-product-safety-alerts
