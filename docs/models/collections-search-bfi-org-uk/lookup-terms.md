# BFI Collections Search Authority Terms API: pricing, parameters and code examples

`collections-search-bfi-org-uk/lookup-terms` · data API · BFI Collections Search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bfi-collections-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=collections-search-bfi-org-uk%2Flookup-terms#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the exact genre, subject, work type or other authority term spelling before searching on it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=collections-search-bfi-org-uk%2Flookup-terms#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=collections-search-bfi-org-uk%2Flookup-terms#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "collections-search-bfi-org-uk/lookup-terms", "database": "ChoiceFilmWorks", "field": "Field_Genre", "term": "west"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('collections-search-bfi-org-uk/lookup-terms', {'database': 'ChoiceFilmWorks', 'field': 'Field_Genre', 'term': 'west'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("collections-search-bfi-org-uk/lookup-terms", {
  "database": "ChoiceFilmWorks",
  "field": "Field_Genre",
  "term": "west"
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
	result, err := c.Run(ctx, "collections-search-bfi-org-uk/lookup-terms", sandbase.Params{
		"database": "ChoiceFilmWorks",
		"field": "Field_Genre",
		"term": "west",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/collections-search-bfi-org-uk/lookup-terms` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `term` | string | yes | Starting point in the alphabetical list.  |
| `field` | string | yes | Field with a lookup list, e.g. Field_Genre or Field_SubjectMuseum on ChoiceFilmWorks. Pattern: ^Field_[A-Za-z0-9_]{1,80}$.  |
| `database` | string | yes | Database.  |
| `search_type` | string |  | Which form's lookup to use; the vocabulary is the same.  |

## Details

This API returns an alphabetical list of controlled-vocabulary terms for a specified catalog field, starting from a given text prefix. It requires the target database name, a field identifier, and an initial search term.

### Use cases

- Finding the exact spelling of an authorized genre or subject before executing a record search.
- Populating autocomplete and dropdown filters for curated catalog search interfaces.
- Browsing available authority terms in alphabetical order for a specific collection field.
- Validating user-entered classification terms against official catalog controlled vocabularies.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/collections-search-bfi-org-uk/lookup-terms" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"database": "ChoiceFilmWorks", "field": "Field_Genre", "term": "west"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `database` | string | Yes | Database. |
| `field` | string | Yes | Field with a lookup list, e.g. Field_Genre or Field_SubjectMuseum on ChoiceFilmWorks. Pattern: ^Field_[A-Za-z0-9_]{1,80}$. |
| `search_type` | string | No | Which form's lookup to use; the vocabulary is the same. |
| `term` | string | Yes | Starting point in the alphabetical list. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "database": "ChoiceFilmWorks",
  "field": "Field_Genre",
  "field_label": "Genre",
  "observed_at_ms": 1798477051478,
  "source_url": "https://collections-search.bfi.org.uk/web/helper/GetLookupValues?searchType=advanced&database=ChoiceFilmWorks&fieldName=Field_Genre&term=west",
  "term": "west",
  "terms": [
    "Western"
  ],
  "total": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `database` | The collection database queried, such as ChoiceFilmWorks. |
| `field` | The field identifier searched, formatted with a Field_ prefix. |
| `field_label` | The human-readable display name for the field. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the response was retrieved. |
| `source_url` | The full source endpoint URL used to retrieve the lookup values. |
| `term` | The query string used as the alphabetical starting position for the browse window. |
| `terms[]` | An authorized vocabulary term matching or alphabetically following the submitted search term. |
| `total` | The total number of vocabulary terms returned in the current lookup window. |

### Notes

- The API returns a single window of up to 32 authority terms starting from the alphabetical position of the term parameter.
- Field identifiers must follow the pattern ^Field_[A-Za-z0-9_]{1,80}$; discover available fields using [collections-search-bfi-org-uk/list-search-fields](list-search-fields.md).
- Returned terms represent exact strings required for untruncated filter conditions when querying collection records.
- Data comes from BFI Collections Search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/collections-search-bfi-org-uk/lookup-terms.json`](../../../catalog/models/collections-search-bfi-org-uk/lookup-terms.json) · Store page: https://www.sandbase.ai/model/collections-search-bfi-org-uk/lookup-terms
