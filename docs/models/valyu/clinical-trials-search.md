# Valyu Clinical Trials Search API: pricing, parameters and code examples

`valyu/clinical-trials-search` · data API · Valyu · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/valyu.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=valyu%2Fclinical-trials-search#inspect)

**Price:** variable (reference: $0.1) · **Modes:** sync

Find clinical study registrations with their protocols, status, and outcomes in natural language.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.1)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Fclinical-trials-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Fclinical-trials-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "valyu/clinical-trials-search", "query": "Clinical trials for semaglutide in type 2 diabetes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('valyu/clinical-trials-search', {'query': 'Clinical trials for semaglutide in type 2 diabetes'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("valyu/clinical-trials-search", {
  "query": "Clinical trials for semaglutide in type 2 diabetes"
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
	result, err := c.Run(ctx, "valyu/clinical-trials-search", sandbase.Params{
		"query": "Clinical trials for semaglutide in type 2 diabetes",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/valyu/clinical-trials-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Natural-language search, such as "Clinical trials for semaglutide in type 2 diabetes".  |
| `max_num_results` | number |  | How many results to return, 1 to 10. Default 5. The price is the same for any count.  |

## Details

The Valyu Clinical Trials Search API returns clinical study records matched and ranked by natural-language relevance. It requires a text query string describing the condition, drug, or trial of interest, and optionally accepts a result limit up to 10. Each result includes study identifiers, protocol text, publication dates, and registry URLs.

### Use cases

- Search for clinical studies evaluating specific drug candidates or medical interventions.
- Retrieve protocol summaries, design criteria, and primary endpoints for a target medical condition.
- Find official ClinicalTrials.gov identifiers (NCT IDs) and direct registry links matching natural-language criteria.
- Extract historical trial registration dates and metadata for competitive pipeline analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/valyu/clinical-trials-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Clinical trials for semaglutide in type 2 diabetes"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Natural-language search, such as "Clinical trials for semaglutide in type 2 diabetes". |
| `max_num_results` | number | No | How many results to return, 1 to 10. Default 5. The price is the same for any count. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "query": "Clinical trials for semaglutide in type 2 diabetes",
  "results": [
    {
      "content": "{\n  \"nct_id\": \"NCT00696657\",\n  \"brief_title\": \"A Randomised Controlled Clinical Trial in Type 2 Diabetes Comparing Semaglutide to Placebo and Liraglutide\",\n ...",
      "data_type": "structured",
      "id": "NCT00696657",
      "length": 295668,
      "metadata": {
        "data_processed_at": "2026-12-28T14:45:30Z",
        "index_decided": true,
        "index_version": "20261228T141119Z",
        "match_score": 1,
        "match_type": "exact",
        "modification_note": "Data from ClinicalTrials.gov, reformatted by Valyu; may not reflect the registry's current record."
      },
      "publication_date": "2008-06-13",
      "relevance_score": 0.97,
      "source": "valyu/valyu-clinical-trials",
      "title": "Investigation of Safety and Efficacy of Five Doses of Semaglutide Versus Placebo and Open-label Liraglutide, as Add on Therapy, in Subjects Diagnosed With Ty...",
      "url": "https://clinicaltrials.gov/study/NCT00696657"
    }
  ],
  "results_by_source": {
    "proprietary": 1,
    "web": 0
  },
  "total_characters": 295668
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The query string submitted in the search request. |
| `results[].id` | The clinical trial registry identifier, typically an NCT number. |
| `results[].title` | The title or brief description of the clinical trial study. |
| `results[].content` | A serialized text or JSON string containing detailed trial protocol data, capped at 25,000 characters. |
| `results[].publication_date` | The initial publication or registration date of the study in YYYY-MM-DD format. |
| `results[].relevance_score` | The relevance ranking score for the result relative to the search query, between 0 and 1. |
| `results[].url` | The direct URL to the source study entry on ClinicalTrials.gov. |
| `results[].metadata.match_type` | The match category assigned to the query result, such as exact. |
| `total_characters` | The total character count across all returned study content fields. |

### Notes

- The max_num_results parameter limits output to an integer between 1 and 10, defaulting to 5.
- The content string is truncated at 25,000 characters per result if the raw record exceeds that size.
- Queries with no matching records return an HTTP 200 with an empty results array.
- To retrieve published scientific literature alongside trial protocols, query [valyu/papers-search](papers-search.md) or [valyu/health-references-search](health-references-search.md).
- Data comes from Valyu and is returned as the source publishes it.

### Pricing

$0.1 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/valyu/clinical-trials-search.json`](../../../catalog/models/valyu/clinical-trials-search.json) · Store page: https://www.sandbase.ai/model/valyu/clinical-trials-search
