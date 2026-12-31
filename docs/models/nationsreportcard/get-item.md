# NAEP Questions Tool Item Details API: pricing, parameters and code examples

`nationsreportcard/get-item` · data API · NAEP Questions Tool · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/naep-questions-tool.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nationsreportcard%2Fget-item#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Reading a NAEP test question found with search_items, with its answer key, rubric, student work and how students nationally performed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nationsreportcard%2Fget-item#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nationsreportcard%2Fget-item#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nationsreportcard/get-item", "id": 90183}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nationsreportcard/get-item', {'id': 90183})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nationsreportcard/get-item", {
  "id": 90183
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
	result, err := c.Run(ctx, "nationsreportcard/get-item", sandbase.Params{
		"id": 90183,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nationsreportcard/get-item` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number | yes | Item id from search_items, such as 90183.  |

## Details

This API returns the full content and metadata for a single released National Assessment of Educational Progress (NAEP) question using its unique item ID. It provides the question prompt in Markdown, scoring guides, correct answers, sample student responses with scorer notes, and national student performance percentages. The only required input is the numeric item ID.

### Use cases

- Display released standardized test questions and answer keys within curriculum planning tools.
- Examine sample student responses and scorer commentary to train teachers on assessment rubrics.
- Analyze national performance distributions and mistake patterns for specific subject skills.
- Reference official NCES source attributions and bookmark URLs for educational research publications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nationsreportcard/get-item" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 90183}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | Yes | Item id from search_items, such as 90183. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "SOURCE: U.S. Department of Education, Institute of Education Sciences, National Center for Education Statistics, National Assessment of Educational Progress ...",
  "block": "8M1",
  "calculator": false,
  "choices": [],
  "citations": [],
  "content_classifications": "Number Properties and Operations, Low",
  "copyright_notice": null,
  "correct_answer": null,
  "difficulty": "easy",
  "grade": 8,
  "grade_kind": "grade",
  "id": 90183,
  "item_format": "short_constructed_response",
  "item_type": "SCR",
  "naep_id": "MACC03819N01S10",
  "number_in_block": 1,
  "observed_at_ms": 1798442606946,
  "performance": {
    "categories": [
      {
        "category": "Off task",
        "correct": false,
        "percent": 0
      }
    ],
    "jurisdiction": "National",
    "percent_correct": 71,
    "source": "SOURCE: U.S. Department of Education, Institute of Education Sciences, National Center for Education Statistics, National Assessment of Educational Progress ...",
    "year": 2024
  },
  "question": "![Screen shot of an interactive question. QUESTION TEXT: Add. Twelve plus open parenthesis negative four close parenthesis plus twelve plus four equals A [bl...",
  "question_id": "2024-8M1 #1",
  "rights": "NAEP material is in the public domain, excluding any third-party copyrighted material it contains (passages, photographs, images), which carries a citation l...",
  "sample_responses": [
    {
      "category": "Correct",
      "comment": "This correct response shows a correct answer of 24.",
      "responses": [
        "24"
      ]
    }
  ],
  "scoring_guide": "Solution:\n\nSample Correct Response:\n\nAnswer: 24\n\nSolution (not required in response)\n\n12 + (−4) + 12 + 4 =\n\n8 + 12 + 4 =\n\n20 + 4 = 24\n\nScore and Description\n...",
  "source_url": "https://www.nationsreportcard.gov/nqt/ETSBookmark?2024-8M1:1",
  "stimuli": [],
  "subject": "mathematics",
  "subject_label": "Mathematics",
  "third_party_copyright": false,
  "year": 2024
}
```

### Response fields

| Field | Meaning |
|---|---|
| `question` | The question prompt and associated visual content formatted as Markdown. |
| `scoring_guide` | Text explanation of the solution, scoring criteria, and rubric descriptions. |
| `correct_answer` | The correct answer key for multiple-choice questions, or null for constructed-response questions. |
| `performance.percent_correct` | The percentage of students nationwide who answered the question correctly. |
| `performance.categories[]` | Array of student response outcomes detailing the category name, whether it was marked correct, and the national percentage. |
| `sample_responses[]` | Sample student answers grouped by score category alongside scorer explanations. |
| `difficulty` | Assessed difficulty level of the item, such as easy, medium, or hard. |
| `content_classifications` | Subject sub-topic and cognitive complexity rating associated with the item. |
| `third_party_copyright` | Boolean indicating whether passages or media are withheld due to third-party copyright restrictions. |
| `source_url` | Permanent bookmark URL to the question on the official Nation's Report Card portal. |

### Notes

- Item IDs can be discovered by searching through [nationsreportcard/search-items](search-items.md).
- Digitally administered questions display in the `question` field as screenshot images containing the question text in their Markdown alt description.
- If an item includes third-party copyrighted material, cited text passages and images are omitted from the response, and citations are returned instead.
- Data comes from NAEP Questions Tool and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nationsreportcard/get-item.json`](../../../catalog/models/nationsreportcard/get-item.json) · Store page: https://www.sandbase.ai/model/nationsreportcard/get-item
