# U.S. CPSC (cpsc.gov) List Recalls API: pricing, parameters and code examples

`cpsc/list-recalls` · data API · U.S. CPSC (cpsc.gov) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-s-cpsc-cpsc-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cpsc%2Flist-recalls#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse or filter recalls by hazard or product category (ids from recall_filter_options), keyword or date window; pass each row's url to get_recall for the full notice.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cpsc%2Flist-recalls#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cpsc%2Flist-recalls#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cpsc/list-recalls"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cpsc/list-recalls', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cpsc/list-recalls", {});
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
	result, err := c.Run(ctx, "cpsc/list-recalls", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cpsc/list-recalls` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based page index; the response's next_page or meta continuation gives the next one.  |
| `query` | string |  | Keyword matched against title, product name, hazard, description and company fields (the site's combined-fields search).  |
| `date_to` | string |  | Latest recall date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `date_from` | string |  | Earliest recall date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `hazard_id` | string |  | Hazard taxonomy term id from recall_filter_options (kind hazard), e.g. 807 = Burn. Pattern: ^[0-9]+$.  |
| `manufactured_in` | string |  | Country of manufacture as printed on the notice, e.g. China.  |
| `product_category_id` | string |  | Product-category taxonomy term id from recall_filter_options (kind product_category), e.g. 3133 = Air Fryer. Pattern: ^[0-9]+$.  |

## Details

This endpoint lists product safety recalls published by the U.S. Consumer Product Safety Commission (CPSC), sorted with the newest notices first. It accepts optional filters for keywords, date ranges, manufacturing country, and specific hazard or product category taxonomy IDs. Each result provides recall summary details including the hazard description, remedy, units affected, and consumer contact channels.

### Use cases

- Monitor consumer recalls within a specific date window for regulatory compliance tracking.
- Filter recalls by taxonomy ID to analyze recurring hazard types like burns or fall risks.
- Search recall notices by country of manufacture to assess supply chain risk.
- Retrieve official recall URLs and pass them to cpsc/get-recall to extract full notice details.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cpsc/list-recalls" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date_from` | string | No | Earliest recall date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `date_to` | string | No | Latest recall date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `hazard_id` | string | No | Hazard taxonomy term id from recall_filter_options (kind hazard), e.g. 807 = Burn. Pattern: ^[0-9]+$. |
| `manufactured_in` | string | No | Country of manufacture as printed on the notice, e.g. China. |
| `page` | number | No | Zero-based page index; the response's next_page or meta continuation gives the next one. |
| `product_category_id` | string | No | Product-category taxonomy term id from recall_filter_options (kind product_category), e.g. 3133 = Air Fryer. Pattern: ^[0-9]+$. |
| `query` | string | No | Keyword matched against title, product name, hazard, description and company fields (the site's combined-fields search). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "filters": {
    "date_from": null,
    "date_to": null,
    "hazard_id": null,
    "manufactured_in": null,
    "product_category_id": null,
    "query": null
  },
  "last_page": 1019,
  "next_page": 1,
  "observed_at_ms": 1798441376090,
  "page": 0,
  "recalls": [
    {
      "consumer_contact": {
        "email": "LiCBCoinBatteryrecall@outlook.com",
        "phone": null,
        "website": null
      },
      "date": "2026-12-17",
      "fiscal_year": 2027,
      "hazard": "The lithium button cell and coin batteries are not in child-resistant packaging and do not bear the warning labels required under Reese’s Law. When button ce...",
      "image_url": "https://www.cpsc.gov/s3fs-public/LiCB1.png?VersionId=Wo5pqzI9qtpj8BS0UJSjmu8R9VW9cCjP",
      "remedy": "Consumers should stop using the batteries immediately, place them in an area that children cannot access and contact LiCB for a full refund. Consumers should...",
      "title": "LiCB Expands Recall of Button Cell and Coin Batteries Due to Risk of Serious Injury or Death from Battery Ingestion; Violate Federal Statute for Child-Resist...",
      "units": "About 107,701 (including about 94,000 that were previously recalled on May 14, 2026)",
      "url": "https://www.cpsc.gov/Recalls/2027/LiCB-Expands-Recall-of-Button-Cell-and-Coin-Batteries-Due-to-Risk-of-Serious-Injury-or-Death-from-Battery-Ingestion-Violate..."
    }
  ],
  "source_url": "https://www.cpsc.gov/Recalls?search_combined_fields=&field_rc_date_value=&field_rc_date_value_1=&field_rc_hazards_target_id=All&field_rc_recall_by_product_ta..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of recall records returned in the current page. |
| `page` | Zero-based index of the current page. |
| `next_page` | Zero-based index of the next page, or null if on the last page. |
| `last_page` | Zero-based index of the final available page of results. |
| `recalls[].title` | Headline of the recall notice describing the affected product and danger. |
| `recalls[].date` | Official publication date of the recall in YYYY-MM-DD format. |
| `recalls[].hazard` | Summary explanation of the danger posed by the recalled product. |
| `recalls[].remedy` | Action required by the consumer, such as returning the item or receiving a replacement. |
| `recalls[].units` | Estimated count of affected product units sold or distributed. |
| `recalls[].url` | Full web URL to the official CPSC recall notice page. |

### Notes

- Pagination is zero-based; increment `page` or use `next_page` to fetch subsequent batches.
- Date parameters `date_from` and `date_to` require the `YYYY-MM-DD` format.
- Taxonomy terms for `hazard_id` and `product_category_id` can be looked up using [cpsc/recall-filter-options](recall-filter-options.md).
- To fetch the full text and metadata of an individual notice, pass `recalls[].url` to [cpsc/get-recall](get-recall.md).
- Data comes from U.S. CPSC (cpsc.gov) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cpsc/list-recalls.json`](../../../catalog/models/cpsc/list-recalls.json) · Store page: https://www.sandbase.ai/model/cpsc/list-recalls
