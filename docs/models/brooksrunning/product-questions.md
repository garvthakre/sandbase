# Brooks Running Product Questions API: pricing, parameters and code examples

`brooksrunning/product-questions` · data API · Brooks Running · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/brooks-running.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=brooksrunning%2Fproduct-questions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Questions people asked about a pid and the answers Brooks or other customers gave.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=brooksrunning%2Fproduct-questions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=brooksrunning%2Fproduct-questions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "brooksrunning/product-questions", "pid": "110497"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('brooksrunning/product-questions', {'pid': '110497'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("brooksrunning/product-questions", {
  "pid": "110497"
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
	result, err := c.Run(ctx, "brooksrunning/product-questions", sandbase.Params{
		"pid": "110497",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/brooksrunning/product-questions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `pid` | string | yes | Master product id (style number), six digits; TurnTo aggregates reviews of every color/size variant under it. Pattern: ^[0-9]{6}$.  |
| `limit` | number |  | Limit.  |
| `offset` | number |  | Offset.  |

## Details

This API returns public customer questions and answers, including official responses from Brooks staff, for a specific product. It requires a six-digit master product style number (`pid`) and supports optional pagination parameters like `limit` and `offset`.

### Use cases

- Display product-specific community questions and answers on an external catalog page.
- Analyze common pre-purchase customer inquiries regarding sizing, width, and gender fit differences.
- Extract official brand advice and staff recommendations for injury-related queries such as plantar fasciitis.
- Audit product listings to identify missing information that frequently prompts customer questions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/brooksrunning/product-questions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"pid": "110497"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |
| `pid` | string | Yes | Master product id (style number), six digits; TurnTo aggregates reviews of every color/size variant under it. Pattern: ^[0-9]{6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "limit": 10,
  "locale": "en_US",
  "next_offset": null,
  "observed_at_ms": 1798474497314,
  "offset": 0,
  "pid": "110497",
  "questions": [
    {
      "answer_count": 1,
      "answers": [
        {
          "created_at": "Aug 31, 2026",
          "created_at_ms": 1788190076000,
          "down_votes": 0,
          "expert_label": null,
          "id": "13504867",
          "is_independent_expert": false,
          "is_staff": true,
          "text": "We recommend going by the description of the width (i.e. narrow, medium, wide, extra-wide) as opposed to the letter designation (i.e. 2A, B, D, 2E, 4E) when ...",
          "up_votes": 0
        }
      ],
      "created_at": "Aug 22, 2026",
      "created_at_ms": 1787455038000,
      "id": "9522548",
      "is_staff": false,
      "locale": "en_US",
      "text": "What is the difference (besides size conversion) in the women's and men's versions of the shoe? I am a woman but like the men's colors better.",
      "up_votes": 0
    }
  ],
  "total": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `pid` | The six-digit master product ID (style number) queried. |
| `total` | Total count of public questions available for the product. |
| `next_offset` | The offset value for the next page of questions, or null if on the final page. |
| `questions[].id` | Unique string identifier for the customer question. |
| `questions[].text` | The question text submitted by the customer. |
| `questions[].created_at_ms` | Unix timestamp in milliseconds representing when the question was posted. |
| `questions[].answer_count` | The total number of answers submitted for this question. |
| `questions[].answers[].id` | Unique string identifier for the answer. |
| `questions[].answers[].text` | The body text of the answer. |
| `questions[].answers[].is_staff` | Boolean flag indicating if the answer was written by a verified Brooks staff member. |

### Notes

- The `pid` parameter requires a six-digit string representing the master product style number (pattern `^[0-9]{6}$`).
- Pagination is handled with `limit` and `offset`, where `next_offset` returns null when no subsequent questions remain.
- Questions aggregate across all color and size variants linked under the master product ID.
- For broader customer sentiment on the same style, check [brooksrunning/product-reviews](product-reviews.md) or [brooksrunning/product-detail](product-detail.md).
- Data comes from Brooks Running and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/brooksrunning/product-questions.json`](../../../catalog/models/brooksrunning/product-questions.json) · Store page: https://www.sandbase.ai/model/brooksrunning/product-questions
