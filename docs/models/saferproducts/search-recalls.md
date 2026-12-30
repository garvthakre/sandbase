# CPSC Recalls (SaferProducts.gov) Search Recalls API: pricing, parameters and code examples

`saferproducts/search-recalls` · data API · CPSC Recalls (SaferProducts.gov) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cpsc-recalls-saferproducts-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=saferproducts%2Fsearch-recalls#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find recalls for a product, brand, retailer or period.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=saferproducts%2Fsearch-recalls#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=saferproducts%2Fsearch-recalls#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "saferproducts/search-recalls", "title": "stroller"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('saferproducts/search-recalls', {'title': 'stroller'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("saferproducts/search-recalls", {
  "title": "stroller"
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
	result, err := c.Run(ctx, "saferproducts/search-recalls", sandbase.Params{
		"title": "stroller",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/saferproducts/search-recalls` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Recalls per page.  |
| `title` | string |  | Case-insensitive substring of the recall title (CPSC RecallTitle).  |
| `cursor` | string |  | Continuation from a previous page (meta.page.next_cursor): the offset of the next recall. Pattern: ^[0-9]+$.  |
| `importer` | string |  | Substring of an importer name.  |
| `retailer` | string |  | Substring of the retailer text (where sold), e.g. Walmart, Amazon.  |
| `description` | string |  | Substring of the recall description.  |
| `distributor` | string |  | Substring of a distributor name.  |
| `manufacturer` | string |  | Substring of a manufacturer name.  |
| `product_name` | string |  | Substring of a recalled product's name.  |
| `product_type` | string |  | Substring of CPSC's product category label, e.g. Cribs, Bicycles.  |
| `recall_date_to` | string |  | Latest recall date, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `recall_date_from` | string |  | Earliest recall date, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API searches consumer product recalls published by the Consumer Product Safety Commission (CPSC) and returns summary metadata ordered newest first. It accepts text filters such as product name, title, brand, or retailer, as well as date ranges. At least one filter must be provided to prevent returning the entire recall database.

### Use cases

- Monitor newly published product recalls for specific brands, manufacturers, or distributors.
- Check whether an e-commerce inventory item or category has active CPSC recalls.
- Track historical safety notices associated with a specific retailer across a given date range.
- Find recall identifiers for a product to retrieve the full notice details with [saferproducts/recall](recall.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/saferproducts/search-recalls" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title": "stroller"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Continuation from a previous page (meta.page.next_cursor): the offset of the next recall. Pattern: ^[0-9]+$. |
| `description` | string | No | Substring of the recall description. |
| `distributor` | string | No | Substring of a distributor name. |
| `importer` | string | No | Substring of an importer name. |
| `limit` | number | No | Recalls per page. |
| `manufacturer` | string | No | Substring of a manufacturer name. |
| `product_name` | string | No | Substring of a recalled product's name. |
| `product_type` | string | No | Substring of CPSC's product category label, e.g. Cribs, Bicycles. |
| `recall_date_from` | string | No | Earliest recall date, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `recall_date_to` | string | No | Latest recall date, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `retailer` | string | No | Substring of the retailer text (where sold), e.g. Walmart, Amazon. |
| `title` | string | No | Case-insensitive substring of the recall title (CPSC RecallTitle). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "offset": 0,
  "recalls": [
    {
      "hazards": [
        "The snap can detach from the recalled bibs and stroller bags, posing a risk of serious injury or death from a choking hazard to young children."
      ],
      "last_publish_date": "2026-07-24",
      "manufacturer_countries": [
        "United States"
      ],
      "product_names": [
        "Personalized Baby Bibs and Stroller Bags"
      ],
      "recall_date": "2026-07-23",
      "recall_id": 10880,
      "recall_number": "26639",
      "remedy_options": [
        "Refund"
      ],
      "title": "Peony Design Recalls Personalized Baby Bibs and Stroller Bags Due to Risk of Serious Injury or Death from Choking Hazard",
      "url": "https://www.cpsc.gov/Recalls/2026/Peony-Design-Recalls-Personalized-Baby-Bibs-and-Stroller-Bags-Due-to-Risk-of-Serious-Injury-or-Death-from-Choking-Hazard"
    }
  ],
  "source_url": "https://www.saferproducts.gov/RestWebServices/Recall?format=json&RecallTitle=stroller",
  "total_results": 115
}
```

### Response fields

| Field | Meaning |
|---|---|
| `offset` | The zero-based starting index of the current page of recall results. |
| `total_results` | The total number of recalls matching all applied search criteria. |
| `source_url` | The upstream SaferProducts REST web service URL used to execute the query. |
| `recalls[].recall_id` | The unique integer identifier for the recall, usable to fetch full recall details. |
| `recalls[].recall_number` | The official CPSC alphanumeric recall campaign identifier. |
| `recalls[].recall_date` | The initial public announcement date of the recall in YYYY-MM-DD format. |
| `recalls[].title` | The headline of the recall notice describing the product and key hazard. |
| `recalls[].product_names[]` | Names of specific products covered under this recall notice. |
| `recalls[].hazards[]` | Descriptions of the specific injury, defect, or safety risks posed by the product. |
| `recalls[].remedy_options[]` | Available corrective actions for consumers, such as Refund, Repair, or Replacement. |

### Notes

- All text filters are case-insensitive substring searches, and all specified filters must match.
- Pagination uses the cursor parameter, which takes the numeric offset string representing the next page start.
- Dates for recall_date_from and recall_date_to must use the YYYY-MM-DD pattern.
- This endpoint returns summary records for CPSC consumer goods; use [saferproducts/recall](recall.md) with recall_id to retrieve units, full remedies, and firm contacts.
- Data comes from CPSC Recalls (SaferProducts.gov) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/saferproducts/search-recalls.json`](../../../catalog/models/saferproducts/search-recalls.json) · Store page: https://www.sandbase.ai/model/saferproducts/search-recalls
