# MSD Manuals Topic Details API: pricing, parameters and code examples

`msdmanuals/get-topic` · data API · MSD Manuals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/msd-manuals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=msdmanuals%2Fget-topic#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After list_topics or search, to read a topic's metadata and codes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=msdmanuals%2Fget-topic#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=msdmanuals%2Fget-topic#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "msdmanuals/get-topic", "url": "https://www.msdmanuals.com/professional/hematology/anemias-caused-by-deficient-erythropoiesis/myelophthisic-anemia"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('msdmanuals/get-topic', {'url': 'https://www.msdmanuals.com/professional/hematology/anemias-caused-by-deficient-erythropoiesis/myelophthisic-anemia'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("msdmanuals/get-topic", {
  "url": "https://www.msdmanuals.com/professional/hematology/anemias-caused-by-deficient-erythropoiesis/myelophthisic-anemia"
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
	result, err := c.Run(ctx, "msdmanuals/get-topic", sandbase.Params{
		"url": "https://www.msdmanuals.com/professional/hematology/anemias-caused-by-deficient-erythropoiesis/myelophthisic-anemia",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/msdmanuals/get-topic` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Topic page URL on msdmanuals.com (as returned by list_topics or search), percent-encoded or with raw Unicode slugs.  |

## Details

The MSD Manuals Get Topic API returns metadata, taxonomy, clinical code mappings, and structural outline data for an individual topic page without the full article text. It requires a single MSD Manuals topic page URL, which can be retrieved from topic listings or search queries.

### Use cases

- Mapping medical conditions to clinical coding systems such as ICD-9, ICD-10, SNOMED CT, and MeSH.
- Extracting chapter hierarchy and article section outlines to navigate topic subheadings.
- Displaying clinical summaries, author credits, and reviewer attributions in clinical knowledge bases.
- Tracking content revision and modification dates to monitor medical reference freshness.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/msdmanuals/get-topic" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.msdmanuals.com/professional/hematology/anemias-caused-by-deficient-erythropoiesis/myelophthisic-anemia"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Topic page URL on msdmanuals.com (as returned by list_topics or search), percent-encoded or with raw Unicode slugs. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "alternates": [],
  "authors": [
    {
      "name": "Gloria F. Gerber",
      "url": "https://www.msdmanuals.com/professional/authors/gerber-gloria"
    }
  ],
  "canonical_url": "https://www.msdmanuals.com/professional/hematology/anemias-caused-by-deficient-erythropoiesis/myelophthisic-anemia",
  "chapter": {
    "title": "Anemias Caused by Deficient Erythropoiesis",
    "url": "https://www.msdmanuals.com/professional/hematology/anemias-caused-by-deficient-erythropoiesis"
  },
  "codes": {
    "icd10": [
      "D61.82"
    ],
    "icd10cm": [],
    "icd11": [],
    "icd9": [
      "284.2"
    ],
    "icd9cm": [],
    "loinc": [],
    "mesh": [],
    "rxnorm": [],
    "snomed_ct": []
  },
  "content_type": "Topic",
  "edition": "professional",
  "english_url": "https://www.msdmanuals.com/professional/hematology/anemias-caused-by-deficient-erythropoiesis/myelophthisic-anemia",
  "item_id": "{F98DAB02-DEE8-4C0F-A4E1-4204FC5F7B4D}",
  "keywords": [
    "normocytic"
  ],
  "letterspine_title": null,
  "locale": "en",
  "modification_date": "20250307",
  "observed_at_ms": 1798441658253,
  "optimized_title": "Myelophthisic Anemia",
  "outline": [
    {
      "index": 1,
      "title": "Etiology",
      "unique_id": "v969432"
    }
  ],
  "reviewers": [
    {
      "name": "Ashkan Emadi",
      "url": "https://www.msdmanuals.com/professional/authors/emadi-ashkan"
    }
  ],
  "revision_date": "2025-03-04T00:00:00Z",
  "section": {
    "title": "Hematology",
    "url": "https://www.msdmanuals.com/professional/hematology"
  },
  "summary": "Myelophthisic anemia is a normocytic, normochromic anemia that occurs when normal marrow space is infiltrated and replaced by nonhematopoietic or abnormal ce...",
  "synonyms": null,
  "template": "MMTopic",
  "title": "Myelophthisic Anemia",
  "unique_id": "v969417",
  "url": "https://www.msdmanuals.com/professional/hematology/anemias-caused-by-deficient-erythropoiesis/myelophthisic-anemia"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `unique_id` | Unique alphanumeric identifier assigned to the topic. |
| `summary` | Brief text summary outlining the clinical condition or topic. |
| `revision_date` | ISO 8601 timestamp indicating when the topic was last revised. |
| `codes` | Object grouping arrays of standardized clinical terminology codes, including ICD-9, ICD-10, MeSH, and SNOMED CT. |
| `codes.icd10[]` | ICD-10 clinical diagnosis code assigned to the topic. |
| `chapter.title` | Name of the parent chapter containing this topic. |
| `authors[].name` | Full name of an author credited on the topic. |
| `outline[].unique_id` | Identifier for an individual subsection within the topic outline. |
| `keywords[]` | Medical search keyword or index term associated with the page. |

### Notes

- Only topic pages with the `MMTopic` template type are supported; chapter and section landing pages will not return topic metadata.
- The `url` parameter accepts either percent-encoded or raw Unicode URLs as returned by [msdmanuals/list-topics](list-topics.md) or [msdmanuals/search](search.md).
- Clinical code lists such as `snomed_ct`, `loinc`, or `mesh` return empty arrays when no standard codes are associated with the topic.
- Data comes from MSD Manuals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/msdmanuals/get-topic.json`](../../../catalog/models/msdmanuals/get-topic.json) · Store page: https://www.sandbase.ai/model/msdmanuals/get-topic
