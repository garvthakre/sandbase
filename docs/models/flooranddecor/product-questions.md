# Floor & Decor Product Questions API: pricing, parameters and code examples

`flooranddecor/product-questions` · data API · Floor & Decor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/floor-decor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=flooranddecor%2Fproduct-questions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read customer Q&A for a product id from search_products or get_product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=flooranddecor%2Fproduct-questions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=flooranddecor%2Fproduct-questions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "flooranddecor/product-questions", "product_id": "100944073"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('flooranddecor/product-questions', {'product_id': '100944073'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("flooranddecor/product-questions", {
  "product_id": "100944073"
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
	result, err := c.Run(ctx, "flooranddecor/product-questions", sandbase.Params{
		"product_id": "100944073",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/flooranddecor/product-questions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `offset` | number |  | Offset.  |
| `product_id` | string | yes | Floor & Decor product id: the numeric SKU at the end of a product URL (e.g. 100944073) or an alphanumeric collection id (e.g. VENATO101). Pattern: ^[A-Za-z0-9_-]{3,40}$.  |

## Details

This API retrieves customer questions and answers for a specified Floor & Decor product along with overall Q&A and review statistics. It requires a valid product ID and supports optional pagination parameters to page through the Q&A thread.

### Use cases

- Analyze recurring customer inquiries about product installation methods and maintenance requirements.
- Display community questions and answers on external product detail pages.
- Identify common pre-purchase product concerns to improve product catalog descriptions.
- Extract verified specialist advice regarding material compatibility and approved cleaners.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/flooranddecor/product-questions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "100944073"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |
| `product_id` | string | Yes | Floor & Decor product id: the numeric SKU at the end of a product URL (e.g. 100944073) or an alphanumeric collection id (e.g. VENATO101). Pattern: ^[A-Za-z0-9_-]{3,40}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "average_rating": null,
  "limit": 10,
  "next_offset": 10,
  "observed_at_ms": 1798474266594,
  "offset": 0,
  "product_id": "100944073",
  "product_name": "Marley Herringbone White Oak Engineered Hardwood",
  "product_url": "https://www.flooranddecor.com/oak-wood/marley-herringbone-white-oak-engineered-hardwood-100944073.html",
  "questions": [
    {
      "answer_count": 1,
      "answers": [
        {
          "id": "8976690",
          "is_best_answer": false,
          "is_brand_answer": false,
          "nickname": "MadisonP F&D Specialist",
          "submitted_at": "2026-09-11T04:45:35.000+00:00",
          "text": "it is recommended to use a cleaner specifically formulated for hardwood floors, such as Bona Hardwood Floor Cleaner, and a microfiber mop for routine mainten..."
        }
      ],
      "details": null,
      "has_best_answer": false,
      "id": "8610415",
      "location": "Chicago il",
      "nickname": "Mark",
      "submitted_at": "2026-09-10T14:55:02.000+00:00",
      "summary": "What floor cleaner is recommended for MARLEY WHITE OAK HERRINGBONE\r\nWIREBRUSHED ENGINEERED HARDWOOD"
    }
  ],
  "review_count": 0,
  "total_answers": 15,
  "total_questions": 15
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The unique Floor & Decor product SKU or alphanumeric collection identifier. |
| `product_name` | The display name of the queried product. |
| `total_questions` | Total count of customer questions recorded for this product. |
| `total_answers` | Total count of answers submitted across all questions for this product. |
| `next_offset` | The offset number to supply in the next request to fetch the subsequent page of questions, or null if no further pages exist. |
| `questions[].id` | The unique identifier string for the specific customer question. |
| `questions[].summary` | The main text or title of the question asked by the customer. |
| `questions[].submitted_at` | ISO 8601 timestamp with UTC offset indicating when the question was submitted. |
| `questions[].answers[].text` | The response body text submitted for the question. |
| `questions[].answers[].nickname` | The display name of the respondent, such as an individual user or a customer service specialist. |

### Notes

- Retrieve valid product IDs using [flooranddecor/search-products](search-products.md) or [flooranddecor/get-product](get-product.md).
- Pagination is controlled using the `offset` and `limit` integer parameters, with `next_offset` provided in the response when more questions remain.
- Review counts are reported as 0 across this catalog, allowing an empty question list to be distinguished from an invalid product ID.
- Data comes from Floor & Decor and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/flooranddecor/product-questions.json`](../../../catalog/models/flooranddecor/product-questions.json) · Store page: https://www.sandbase.ai/model/flooranddecor/product-questions
