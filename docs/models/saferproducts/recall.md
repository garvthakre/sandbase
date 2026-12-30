# CPSC Recalls (SaferProducts.gov) Recall API: pricing, parameters and code examples

`saferproducts/recall` · data API · CPSC Recalls (SaferProducts.gov) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cpsc-recalls-saferproducts-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=saferproducts%2Frecall#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read the full recall notice once you have its number (from search_recalls or the cpsc.gov notice).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=saferproducts%2Frecall#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=saferproducts%2Frecall#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "saferproducts/recall", "recall_id": 10880}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('saferproducts/recall', {'recall_id': 10880})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("saferproducts/recall", {
  "recall_id": 10880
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
	result, err := c.Run(ctx, "saferproducts/recall", sandbase.Params{
		"recall_id": 10880,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/saferproducts/recall` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `recall_id` | number |  | CPSC RecallID, e.g. 10880. Give this or recall_number.  |
| `recall_number` | string |  | CPSC recall number, e.g. 26639 (the number in the recall notice). Give this or recall_id. Pattern: ^ *[0-9]{5}[A-Za-z]? *$.  |

## Details

This API retrieves complete details for a single Consumer Product Safety Commission (CPSC) recall notice. It requires either a numeric RecallID or a standard five-digit CPSC recall number. The returned payload includes product names and unit counts, descriptions, identified hazards, remedies, injuries, manufacturer information, and image URLs.

### Use cases

- Display comprehensive safety and return instructions on an e-commerce product recall notice page.
- Cross-reference internal inventory SKU or UPC data against affected products and unit counts.
- Check incident and injury history for specific consumer products during safety audits.
- Retrieve official product photographs and captions to help customer support identify affected items.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/saferproducts/recall" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"recall_id": 10880}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `recall_id` | number | No | CPSC RecallID, e.g. 10880. Give this or recall_number. |
| `recall_number` | string | No | CPSC recall number, e.g. 26639 (the number in the recall notice). Give this or recall_id. Pattern: ^ *[0-9]{5}[A-Za-z]? *$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "consumer_contact": "Peony Design by email at peonydesigncoshoppe@gmail.com for more information.",
  "description": "This recall involves Peony Design personalized handmade baby bibs and stroller bags. The bibs have scalloped edges, a snap closure, and personalized embroide...",
  "distributors": [],
  "hazards": [
    "The snap can detach from the recalled bibs and stroller bags, posing a risk of serious injury or death from a choking hazard to young children."
  ],
  "images": [
    {
      "caption": "Recalled bib with strawberry print",
      "url": "https://www.cpsc.gov/s3fs-public/peony-1.png"
    }
  ],
  "importers": [],
  "injuries": [
    "The firm received three reported incidents of a broken snap on a bib and a broken snap on two stroller bags. No injuries have been reported."
  ],
  "last_publish_date": "2026-07-24",
  "manufacturer_countries": [
    "United States"
  ],
  "manufacturers": [
    "Peony Design Co., of Howell, MI"
  ],
  "products": [
    {
      "category_id": null,
      "name": "Personalized Baby Bibs and Stroller Bags",
      "type": null,
      "units": "About 52"
    }
  ],
  "recall_date": "2026-07-23",
  "recall_id": 10880,
  "recall_number": "26639",
  "related_urls": [],
  "remedies": [
    "Consumers should take the recalled baby bibs and stroller bags away from children immediately, stop using them, and contact Peony Design to receive a full re..."
  ],
  "remedy_options": [
    "Refund"
  ],
  "retailers": [
    "Online at Etsy.com from October 2025 through July 2026 for between $15 and $45."
  ],
  "source_url": "https://www.saferproducts.gov/RestWebServices/Recall?format=json&RecallID=10880",
  "title": "Peony Design Recalls Personalized Baby Bibs and Stroller Bags Due to Risk of Serious Injury or Death from Choking Hazard",
  "upcs": [],
  "url": "https://www.cpsc.gov/Recalls/2026/Peony-Design-Recalls-Personalized-Baby-Bibs-and-Stroller-Bags-Due-to-Risk-of-Serious-Injury-or-Death-from-Choking-Hazard"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `recall_id` | The unique internal integer identifier assigned to the recall by the CPSC. |
| `recall_number` | The official public CPSC recall notice number as a string. |
| `title` | The headline of the recall notice describing the affected product and primary hazard. |
| `recall_date` | The original publication date of the recall in YYYY-MM-DD format. |
| `hazards[]` | A list of text descriptions explaining the specific failure modes and health risks. |
| `products[].units` | The estimated quantity of affected units distributed or sold. |
| `remedy_options[]` | A list of actions offered to consumers, such as Refund, Replace, or Repair. |
| `injuries[]` | Summaries of reported incidents, property damage, or physical harm associated with the product. |
| `images[].url` | The direct public URL to an official photograph of the recalled item. |
| `consumer_contact` | Contact details and instructions for consumers to reach the responsible company. |

### Notes

- Requests require either `recall_id` as a number or `recall_number` as a five-digit string (optionally ending in a single letter).
- If you do not have a recall identifier, search by product name, company, or date using [saferproducts/search-recalls](search-recalls.md).
- Empty fields such as `upcs`, `importers`, or `distributors` return empty JSON arrays when no data was recorded in the notice.
- Data comes from CPSC Recalls (SaferProducts.gov) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/saferproducts/recall.json`](../../../catalog/models/saferproducts/recall.json) · Store page: https://www.sandbase.ai/model/saferproducts/recall
