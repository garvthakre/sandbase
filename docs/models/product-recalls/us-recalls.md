# Product Recalls US Safety Notices API: pricing, parameters and code examples

`product-recalls/us-recalls` · data API · Product Recalls · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/product-recalls.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=product-recalls%2Fus-recalls#inspect)

**Price:** $0.001 per run in this example (actual price may vary) · **Modes:** sync

List US consumer product safety recalls with details on hazards, affected units, and remedies. Filter notices by keyword, manufacturer name, or date range.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.001 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=product-recalls%2Fus-recalls#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=product-recalls%2Fus-recalls#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "product-recalls/us-recalls"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('product-recalls/us-recalls', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("product-recalls/us-recalls", {});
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
	result, err := c.Run(ctx, "product-recalls/us-recalls", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/product-recalls/us-recalls` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date_to` | string |  | Only up to this date, YYYY-MM-DD.  |
| `keyword` | string |  | Search term, up to 100 characters, such as charger. On eu_recalls every word must match; on uk_recalls it can also be an ASIN or SKU. Required on search.  |
| `date_from` | string |  | Only from this date on, YYYY-MM-DD.  |
| `page_token` | string |  | Pagination token: omit it for the first page, then pass back the next_page_token you received, unchanged and with the same other parameters. Each page is one call; the last page has no next_page_token.  |
| `manufacturer` | string |  | Only recalls whose manufacturer name contains this word, such as Ningbo. It matches the manufacturer named in the notice; search brands with keyword.  |

## Details

This endpoint returns United States consumer product recalls announced by the CPSC, ordered with newest notices first. It details product names, hazard descriptions, remedy actions, retailer details, and images. Requests accept optional search terms, manufacturer filters, and date constraints, defaulting to the previous 180 days if left blank.

### Use cases

- Screen retail inventory against active consumer product safety notices.
- Alert customers regarding safety hazards tied to items in their order history.
- Track competitor defect notices and recall trends across specific manufacturing regions.
- Display safety recall notices directly on e-commerce catalog pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/product-recalls/us-recalls" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date_from` | string | No | Only from this date on, YYYY-MM-DD. |
| `date_to` | string | No | Only up to this date, YYYY-MM-DD. |
| `keyword` | string | No | Search term, up to 100 characters, such as charger. On eu_recalls every word must match; on uk_recalls it can also be an ASIN or SKU. Required on search. |
| `manufacturer` | string | No | Only recalls whose manufacturer name contains this word, such as Ningbo. It matches the manufacturer named in the notice; search brands with keyword. |
| `page_token` | string | No | Pagination token: omit it for the first page, then pass back the next_page_token you received, unchanged and with the same other parameters. Each page is one call; the last page has no next_page_token. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "us_recalls",
  "count": 20,
  "next_page_token": "pt1.L7-d9uqDlgDcYnUILbj36zcH85_A7JPalKq-TAJfMu9z0VcMnaFZ5q3j6H_5m865sEYJj1Irxf_csqDhR0bru61lGVee54F2XMNa7BPz-ALPTCmo1cS6qfV4korWWOLSvZB7lJ0RkhDYGUSTimO62cAXe...",
  "pagination": {
    "has_more": true,
    "page": 1,
    "stop_reason": null
  },
  "platform": "product_recalls",
  "results": [
    {
      "attribution": "US Consumer Product Safety Commission (CPSC) SaferProducts Recall API (https://www.saferproducts.gov). Public Domain.",
      "collected_at": "2026-12-27T14:54:41+00:00",
      "description": "This recall involves Vuly Play’s home playground equipment: the Vuly Max 2.1 swing sets and the Quest 2.1 monkey bar playsets. Only the sets’ swing seat, sol...",
      "hazards": [
        "The swing’s seats in the playground equipment can detach, posing a risk of serious injury from fall hazard."
      ],
      "image_urls": [
        "https://www.cpsc.gov/s3fs-public/American1.gif"
      ],
      "last_published_date": "2026-12-17",
      "license": "Public-Domain",
      "manufacturer_countries": [
        "China"
      ],
      "manufacturers": [],
      "platform": "product_recalls",
      "products": [
        "Vuly Play Max 2.1 Swing Sets and Quest 2.1 Monkey Bar Playsets"
      ],
      "rank": 1,
      "recall_date": "2026-12-17",
      "recall_id": "11101",
      "recall_number": "27137",
      "remedies": [
        "Consumers should stop using the swing’s seats immediately and contact Vuly Play for a free replacement swing seat, including shipping and swing removal instr..."
      ],
      "remedy_options": [
        "Replace"
      ],
      "retailers": [
        "Sold Online At:\nVulyplay.com from October 2025 through September 2026 for between $30 and $59 for the individual swing and for between $1,050 and $4,000 for ..."
      ],
      "source": "us_cpsc",
      "title": "American Play Recalls Vuly Play Children’s Playground Equipment Due to Risk of Serious Injury from Fall Hazard",
      "total_count": 275,
      "units_affected": [
        "About 9,236 (In addition, about 1,278 were sold in Canada)"
      ],
      "upcs": [],
      "url": "https://www.cpsc.gov/Recalls/2027/American-Play-Recalls-Vuly-Play-Childrens-Playground-Equipment-Due-to-Risk-of-Serious-Injury-from-Fall-Hazard"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].recall_id` | Unique identifier assigned to the recall entry. |
| `results[].title` | Headline summarizing the recall notice and the products involved. |
| `results[].products[]` | Names of specific consumer items subject to the safety recall. |
| `results[].hazards[]` | Descriptions of safety risks or potential injuries associated with the goods. |
| `results[].remedies[]` | Corrective instructions available to consumers, including refunds or replacements. |
| `results[].units_affected[]` | Estimated count of product units covered under the notice. |
| `results[].image_urls[]` | Direct web links to photographs of the recalled merchandise. |
| `results[].retailers[]` | Sellers, online platforms, and sales date spans associated with the items. |
| `next_page_token` | Pagination string required to fetch the next set of items. |

### Notes

- Dates require the YYYY-MM-DD format for date_from and date_to.
- Responses deliver 20 records per page up to a ceiling of 1,000 records per query.
- For pagination, submit the next_page_token value as the page_token parameter alongside matching query filters.
- Omitting date filters defaults results to notices from the past 180 days.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/product-recalls/us-recalls.json`](../../../catalog/models/product-recalls/us-recalls.json) · Store page: https://www.sandbase.ai/model/product-recalls/us-recalls
