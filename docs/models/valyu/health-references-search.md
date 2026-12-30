# Valyu Health References Search API: pricing, parameters and code examples

`valyu/health-references-search` · data API · Valyu · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/valyu.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=valyu%2Fhealth-references-search#inspect)

**Price:** variable (reference: $0.06) · **Modes:** sync

Find FDA drug labels and WHO Global Health Observatory statistics in natural language.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.06)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Fhealth-references-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Fhealth-references-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "valyu/health-references-search", "query": "Ozempic FDA drug label"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('valyu/health-references-search', {'query': 'Ozempic FDA drug label'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("valyu/health-references-search", {
  "query": "Ozempic FDA drug label"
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
	result, err := c.Run(ctx, "valyu/health-references-search", sandbase.Params{
		"query": "Ozempic FDA drug label",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/valyu/health-references-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Natural-language search, such as "Ozempic FDA drug label".  |
| `max_num_results` | number |  | How many results to return, 1 to 10. Default 5. The price is the same for any count.  |
| `included_sources` | array |  | Datasets to search, from valyu/valyu-drug-labels, valyu/valyu-who-gho. Default: all of them.  |

## Details

The Valyu Health References Search API retrieves relevant passages from FDA drug labels and World Health Organization (WHO) Global Health Observatory data. It requires a natural-language search query and returns matching excerpts formatted as Markdown. Results can be filtered to specific datasets and limited by result count.

### Use cases

- Looking up dosage, contraindications, and warning sections from approved FDA drug labels.
- Accessing WHO Global Health Observatory statistics for global disease and mortality analysis.
- Verifying pharmaceutical formulations, active ingredients, and SetIDs across drug packaging inserts.
- Integrating regulatory healthcare reference material into clinical research and automated workflow tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/valyu/health-references-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Ozempic FDA drug label"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Natural-language search, such as "Ozempic FDA drug label". |
| `max_num_results` | number | No | How many results to return, 1 to 10. Default 5. The price is the same for any count. |
| `included_sources` | array<string> | No | Datasets to search, from valyu/valyu-drug-labels, valyu/valyu-who-gho. Default: all of them. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "query": "Ozempic FDA drug label",
  "results": [
    {
      "content": "# OZEMPIC (SEMAGLUTIDE) INJECTION, SOLUTION [NOVO NORDISK PHARMACEUTICAL INDUSTRIES, LP]\n**SetId:** adec4fd2-6858-4c99-91d4-531f5f2a2d79\n\n## WARNING: RISK OF...",
      "data_type": "unstructured",
      "id": "dailymed-adec4fd2-6858-4c99-91d4-531f5f2a2d79",
      "length": 25000,
      "metadata": {},
      "publication_date": "2026-06-10",
      "relevance_score": 0.97,
      "source": "valyu/valyu-drug-labels",
      "title": "OZEMPIC (SEMAGLUTIDE) INJECTION, SOLUTION [NOVO NORDISK PHARMACEUTICAL INDUSTRIES, LP]",
      "url": "https://dailymed.nlm.nih.gov/dailymed/drugInfo.cfm?setid=adec4fd2-6858-4c99-91d4-531f5f2a2d79"
    }
  ],
  "results_by_source": {
    "proprietary": 1,
    "web": 0
  },
  "total_characters": 25000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The search query string submitted in the API request. |
| `results[].title` | The headline or official name of the referenced document or drug formulation. |
| `results[].content` | Extracted document text formatted in Markdown, capped at 25,000 characters per item. |
| `results[].id` | The unique identifier for the source record, such as a DailyMed SetID reference. |
| `results[].source` | The source dataset identifier for the record, such as valyu/valyu-drug-labels or valyu/valyu-who-gho. |
| `results[].relevance_score` | A normalized floating-point value indicating how closely the document matches the search query. |
| `results[].publication_date` | The effective or revision date of the record in YYYY-MM-DD format. |
| `results[].url` | The canonical web URL to the original document on DailyMed or WHO portals. |
| `total_characters` | The combined character count of all text returned in the results array. |

### Notes

- The max_num_results parameter accepts values between 1 and 10 and defaults to 5.
- Queries can be scoped to specific datasets using included_sources with values 'valyu/valyu-drug-labels' or 'valyu/valyu-who-gho'.
- Each returned content passage is truncated to a maximum of 25,000 characters.
- To retrieve scientific literature or active research studies, see [valyu/papers-search](papers-search.md) and [valyu/clinical-trials-search](clinical-trials-search.md).
- Data comes from Valyu and is returned as the source publishes it.

### Pricing

$0.06 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/valyu/health-references-search.json`](../../../catalog/models/valyu/health-references-search.json) · Store page: https://www.sandbase.ai/model/valyu/health-references-search
