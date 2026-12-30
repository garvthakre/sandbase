# Wikidata Search Entities API: pricing, parameters and code examples

`wikidata/search-entities` · data API · Wikidata · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wikidata.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wikidata%2Fsearch-entities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the Wikidata id (Q-number) of a company, brand, person or concept from its name, or a property id (P-number) from its label (`type: property`).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wikidata%2Fsearch-entities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wikidata%2Fsearch-entities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wikidata/search-entities", "query": "haswbstatement:P31=Q4830453 Anthropic"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wikidata/search-entities', {'query': 'haswbstatement:P31=Q4830453 Anthropic'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wikidata/search-entities", {
  "query": "haswbstatement:P31=Q4830453 Anthropic"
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
	result, err := c.Run(ctx, "wikidata/search-entities", sandbase.Params{
		"query": "haswbstatement:P31=Q4830453 Anthropic",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wikidata/search-entities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string |  | `item` (default) or `property`.  |
| `limit` | number |  | Results per page, 1-50 (default 10).  |
| `query` | string | yes | Text to match against labels and aliases (prefix match, case-insensitive).  |
| `offset` | number |  | Zero-based offset of the first result: the `next_offset` of the previous page (default 0).  |
| `language` | string |  | Language of the search terms and of the returned label/description (default `en`). Pattern: ^[a-z]{2,3}(-[a-zA-Z0-9]{1,8})*$.  |

## Details

This API searches Wikidata items or properties by matching prefix text against labels and aliases. It requires a text query and returns a list of matching entities with their identifiers, labels, descriptions, and pagination tokens. Optional parameters allow setting the search language, result limit up to 50, and entity type.

### Use cases

- Resolve organization, person, or concept names to their corresponding Wikidata Q-numbers.
- Power typeahead and autocomplete search inputs for entity selection fields in user interfaces.
- Look up Wikidata property identifiers (P-numbers) by their human-readable labels.
- Retrieve localized entity labels and descriptions by providing a specific language code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wikidata/search-entities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "haswbstatement:P31=Q4830453 Anthropic"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Language of the search terms and of the returned label/description (default `en`). Pattern: ^[a-z]{2,3}(-[a-zA-Z0-9]{1,8})*$. |
| `limit` | number | No | Results per page, 1-50 (default 10). |
| `offset` | number | No | Zero-based offset of the first result: the `next_offset` of the previous page (default 0). |
| `query` | string | Yes | Text to match against labels and aliases (prefix match, case-insensitive). |
| `type` | string | No | `item` (default) or `property`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 0,
  "language": "en",
  "next_offset": null,
  "observed_at_ms": 1798437269929,
  "query": "haswbstatement:P31=Q4830453 Anthropic",
  "results": [],
  "source_url": "https://www.wikidata.org/w/api.php?action=wbsearchentities&search=haswbstatement%3AP31%3DQ4830453+Anthropic&language=en&uselang=en&type=item&limit=10&continu...",
  "type": "item"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of matching entities returned in the current response page. |
| `language` | The language code used for term matching and label or description display. |
| `next_offset` | The zero-based integer offset to pass into the next request for pagination, or null if there are no more results. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the upstream query was executed. |
| `query` | The exact search string submitted in the request. |
| `results` | The list of matched Wikidata entities for the search query. |
| `source_url` | The upstream Wikidata Action API URL executed to retrieve the result set. |
| `type` | The entity type evaluated in the search, either item or property. |

### Notes

- Results per page are configured using `limit` (1 to 50, default 10), and subsequent pages are retrieved by passing `next_offset` into the `offset` parameter.
- Queries use case-insensitive prefix matching on labels and aliases; syntax filters such as `haswbstatement:` are not supported and return zero results.
- To filter entities by statements or search descriptions and full text, use [wikidata/fulltext-search](fulltext-search.md).
- After finding an entity ID (Q-number), fetch its complete statements and claims using [wikidata/get-entity](get-entity.md).
- Data comes from Wikidata and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wikidata/search-entities.json`](../../../catalog/models/wikidata/search-entities.json) · Store page: https://www.sandbase.ai/model/wikidata/search-entities
