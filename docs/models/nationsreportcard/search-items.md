# NAEP Questions Tool Search Items API: pricing, parameters and code examples

`nationsreportcard/search-items` · data API · NAEP Questions Tool · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/naep-questions-tool.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nationsreportcard%2Fsearch-items#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding NAEP test questions for practice, assessment design or curriculum alignment by subject, grade, year, topic or difficulty, before get_item reads one.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nationsreportcard%2Fsearch-items#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nationsreportcard%2Fsearch-items#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nationsreportcard/search-items", "grade": 8, "subject": "mathematics"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nationsreportcard/search-items', {'grade': 8, 'subject': 'mathematics'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nationsreportcard/search-items", {
  "grade": 8,
  "subject": "mathematics"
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
	result, err := c.Run(ctx, "nationsreportcard/search-items", sandbase.Params{
		"grade": 8,
		"subject": "mathematics",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nationsreportcard/search-items` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Words that must all appear in the item description, such as 'fractions' or 'great migration'.  |
| `grade` | number | yes | Grade 4, 8 or 12 (arts 8, economics 12, technology-engineering-literacy 8); long-term trend subjects use student ages 9, 13 or 17.  |
| `limit` | number |  | Limit.  |
| `years` | array |  | Assessment years to search (list_subjects with subject and grade lists them). Every year when left out.  |
| `subject` | string | yes | Subject slug from list_subjects: arts, civics, economics, geography, us-history, mathematics, reading, science, technology-engineering-literacy, writing, ltt-mathematics or ltt-reading (long-term trend). A tool code…  |
| `difficulty` | string |  | NAEP's difficulty rating.  |
| `item_format` | string |  | Only multiple-choice and other selected-response items, or short or extended written-answer items.  |
| `content_area` | string |  | Case-insensitive part of a content area or classification name from list_subjects, such as Algebra, Geometry or Literary.  |
| `continuation` | string |  | Cursor from a previous call's continuation.  |

## Details

This API returns released NAEP assessment questions and their metadata for a specified subject and grade or age group. Each record includes question identifiers, format details, content area classification, descriptions, and URLs to view the item in the assessment tool. Results can be filtered by assessment year, question format, difficulty rating, content area, and keyword searches.

### Use cases

- Find released math questions for Grade 8 focused on geometry to construct benchmark practice tests.
- Locate historical reading passages and questions from specific assessment years to align classroom curriculum with NAEP standards.
- Filter for short or extended constructed-response questions to review rubric styles across subject domains.
- Retrieve item IDs by keyword to fetch complete question assets and scoring guides using the get_item endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nationsreportcard/search-items" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"grade": 8, "subject": "mathematics"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `content_area` | string | No | Case-insensitive part of a content area or classification name from list_subjects, such as Algebra, Geometry or Literary. |
| `continuation` | string | No | Cursor from a previous call's continuation. |
| `difficulty` | string | No | NAEP's difficulty rating. |
| `grade` | number | Yes | Grade 4, 8 or 12 (arts 8, economics 12, technology-engineering-literacy 8); long-term trend subjects use student ages 9, 13 or 17. |
| `item_format` | string | No | Only multiple-choice and other selected-response items, or short or extended written-answer items. |
| `limit` | number | No | Limit. |
| `q` | string | No | Words that must all appear in the item description, such as 'fractions' or 'great migration'. |
| `subject` | string | Yes | Subject slug from list_subjects: arts, civics, economics, geography, us-history, mathematics, reading, science, technology-engineering-literacy, writing, ltt-mathematics or ltt-reading (long-term trend). A tool code such as MAT also works. |
| `years` | array<number> | No | Assessment years to search (list_subjects with subject and grade lists them). Every year when left out. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "SOURCE: U.S. Department of Education, Institute of Education Sciences, National Center for Education Statistics, National Assessment of Educational Progress ...",
  "available_years": [
    1990
  ],
  "count": 25,
  "grade": 8,
  "grade_kind": "grade",
  "items": [
    {
      "block": "8M4",
      "classification": "Geometry",
      "complexity": null,
      "content_area": "Geometry",
      "description": "Respond to classmates to describe the faces of a crystal (calculator available)",
      "difficulty": null,
      "grade": 8,
      "id": 106250,
      "interactive_url": "https://enaep.cotw-ng.naep.ed.gov/cotw/8/MAT/VR563785/toolbarOn",
      "item_format": "selected_response",
      "item_type": "MC",
      "naep_id": "MACC04804N01RK0",
      "number_in_block": 3,
      "question_id": "2026-8M4 #3",
      "source_url": "https://www.nationsreportcard.gov/nqt/ETSBookmark?2026-8M4:3",
      "year": 2026
    }
  ],
  "observed_at_ms": 1798442604219,
  "offset": 0,
  "query": {
    "content_area": null,
    "difficulty": null,
    "item_format": null,
    "q": null
  },
  "rights": "NAEP material is in the public domain, excluding any third-party copyrighted material it contains (passages, photographs, images), which carries a citation l...",
  "source_url": "https://www.nationsreportcard.gov/nqt/searchquestions",
  "subject": "mathematics",
  "subject_label": "Mathematics",
  "total": 549,
  "years": [
    1990
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of assessment items returned in the current response page. |
| `total` | The total count of released items matching the search parameters across all pages. |
| `items[].id` | The unique numeric identifier for the NAEP assessment item. |
| `items[].question_id` | A composite identifier indicating the assessment year, block code, and question position number, formatted as '{year}-{block} #{position}'. |
| `items[].naep_id` | The alphanumeric NAEP accession identifier assigned to the item. |
| `items[].content_area` | The academic subtopic or subject domain category evaluated by the question. |
| `items[].item_format` | The response mechanism for the item, such as 'selected_response' for multiple-choice or written-answer formats. |
| `items[].interactive_url` | A direct web link to interact with or render the question within the digital NAEP testing interface. |
| `items[].source_url` | A permalink bookmark pointing to the item's entry on the Nation's Report Card question tool. |
| `available_years[]` | An array of calendar years where assessment questions are available for the selected subject and grade. |

### Notes

- Valid values for `subject` and eligible assessment years for each grade can be retrieved via [nationsreportcard/list-subjects](list-subjects.md).
- Once an item's numeric `id` is retrieved, full question contents and scoring details can be accessed using [nationsreportcard/get-item](get-item.md).
- Standard assessments use grades 4, 8, or 12, whereas long-term trend subjects (`ltt-mathematics`, `ltt-reading`) require student ages 9, 13, or 17.
- Paginate through matching question sets by passing the cursor value from a previous response into the `continuation` parameter.
- Data comes from NAEP Questions Tool and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nationsreportcard/search-items.json`](../../../catalog/models/nationsreportcard/search-items.json) · Store page: https://www.sandbase.ai/model/nationsreportcard/search-items
