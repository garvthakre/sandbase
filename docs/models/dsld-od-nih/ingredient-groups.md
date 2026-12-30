# NIH Dietary Supplement Label Database Ingredient Groups API: pricing, parameters and code examples

`dsld-od-nih/ingredient-groups` · data API · NIH Dietary Supplement Label Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nih-dietary-supplement-label-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dsld-od-nih%2Fingredient-groups#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search canonical supplement ingredient groups, label synonyms, and fact-sheet links from NIH DSLD by entering a search term and optional query method.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dsld-od-nih%2Fingredient-groups#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dsld-od-nih%2Fingredient-groups#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dsld-od-nih/ingredient-groups", "term": "ashwagandha"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dsld-od-nih/ingredient-groups', {'term': 'ashwagandha'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dsld-od-nih/ingredient-groups", {
  "term": "ashwagandha"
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
	result, err := c.Run(ctx, "dsld-od-nih/ingredient-groups", sandbase.Params{
		"term": "ashwagandha",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dsld-od-nih/ingredient-groups` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `term` | string | yes | Keyword, group name, or a single letter / `Other` for by_letter  |
| `method` | string |  | Method.  |
| `offset` | number |  | Zero-based offset of the first hit; pass `next_offset` from the previous page  |
| `page_size` | number |  | Hits per page (1-100)  |

## Details

This API returns canonical dietary supplement ingredient groups from the NIH Dietary Supplement Label Database (DSLD), including mapped categories, label synonyms, and external fact-sheet links. Requests require a search term alongside an optional query method, pagination offset, and page size.

### Use cases

- Map arbitrary ingredient names found on product labels to standardized DSLD canonical names.
- Retrieve scientific research and clinical trial links for specific supplement ingredients.
- Discover label synonyms and spelling variations before querying product search endpoints.
- Browse dietary supplement ingredient groups alphabetically by leading letter.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dsld-od-nih/ingredient-groups" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"term": "ashwagandha"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `method` | string | No | Method. |
| `offset` | number | No | Zero-based offset of the first hit; pass `next_offset` from the previous page |
| `page_size` | number | No | Hits per page (1-100) |
| `term` | string | Yes | Keyword, group name, or a single letter / `Other` for by_letter |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "groups": [
    {
      "categories": [
        "botanical"
      ],
      "factsheets": [
        {
          "link": "http://clinicaltrials.gov/ct2/results?intr=%22Ashwagandha%22+%22dietary+supplements%22",
          "name": "Ashwagandha (ClinicalTrials.gov)"
        }
      ],
      "group_id": "11",
      "group_name": "Ashwagandha",
      "nutrient_info": [],
      "synonyms": [
        "100% pure organic ashwagandha root powder"
      ],
      "url": "https://dsld.od.nih.gov/ingredient/Ashwagandha"
    }
  ],
  "method": "by_keyword",
  "next_offset": null,
  "observed_at_ms": 1798476232070,
  "offset": 0,
  "page_size": 20,
  "source_url": "https://api.ods.od.nih.gov/dsld/v9/ingredient-groups/?method=by_keyword&term=ashwagandha&size=20&from=0",
  "term": "ashwagandha",
  "total_count": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `groups[].group_id` | Unique string identifier for the ingredient group. |
| `groups[].group_name` | Canonical name of the ingredient group. |
| `groups[].categories[]` | Classification category assigned to the ingredient group, such as botanical. |
| `groups[].synonyms[]` | Raw text variations and spellings of the ingredient as they appear on supplement labels. |
| `groups[].factsheets[].name` | Display title of an external fact sheet or reference query. |
| `groups[].factsheets[].link` | URL pointing to reference information, such as PubMed or ClinicalTrials.gov searches. |
| `groups[].url` | Direct URL to the ingredient's profile page on the DSLD website. |
| `total_count` | Total number of ingredient groups matching the query. |
| `next_offset` | Offset value to pass in subsequent requests to retrieve the next page of results, or null if on the last page. |

### Notes

- The `method` parameter accepts values such as `by_keyword`, `by_letter`, and `factsheet`.
- When using `by_letter`, supply a single character or `Other` in the `term` parameter.
- Pagination uses zero-based `offset` and supports a `page_size` between 1 and 100.
- Use the canonical `group_name` resolved from this endpoint to filter products in [dsld-od-nih/search-labels](search-labels.md).
- Data comes from NIH Dietary Supplement Label Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dsld-od-nih/ingredient-groups.json`](../../../catalog/models/dsld-od-nih/ingredient-groups.json) · Store page: https://www.sandbase.ai/model/dsld-od-nih/ingredient-groups
