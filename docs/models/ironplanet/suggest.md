# IronPlanet Suggest API: pricing, parameters and code examples

`ironplanet/suggest` · data API · IronPlanet · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ironplanet.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ironplanet%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a free-text equipment keyword into the category slug / make filter that `list_equipment` needs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ironplanet%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ironplanet%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ironplanet/suggest", "term": "exca"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ironplanet/suggest', {'term': 'exca'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ironplanet/suggest", {
  "term": "exca"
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
	result, err := c.Run(ctx, "ironplanet/suggest", sandbase.Params{
		"term": "exca",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ironplanet/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `term` | string | yes | Keyword prefix typed in the search box, e.g. `exca`, `bobcat`.  |

## Details

This API returns search autocomplete suggestions and listing counts for a given equipment keyword prefix. It resolves free-text queries into structured category IDs, make filters, and category slugs. The request requires a single string parameter containing the search prefix.

### Use cases

- Populate real-time autocomplete dropdowns in equipment search interfaces.
- Map user search keywords to structured category slugs and manufacturer filters for [ironplanet/list-equipment](list-equipment.md).
- Display total available listing counts next to suggested equipment types.
- Validate whether a search phrase corresponds to an existing equipment category or brand.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ironplanet/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"term": "exca"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `term` | string | Yes | Keyword prefix typed in the search box, e.g. `exca`, `bobcat`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798474467213,
  "source_url": "https://www.ironplanet.com/jsp/s/search/autocomplete.do?regex=exca&incCustom=true",
  "suggestions": [
    {
      "category_id": 3,
      "category_slug": "Excavators",
      "count": 4213,
      "keyword_navigable": true,
      "label": "Excavators",
      "make": null
    }
  ],
  "term": "exca"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `term` | The search prefix string submitted in the query. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the response was retrieved. |
| `suggestions[]` | List of autocomplete suggestions matching the input term. |
| `suggestions[].label` | The display name of the suggested category, phrase, or make. |
| `suggestions[].category_id` | The numeric identifier for the matched equipment category. |
| `suggestions[].category_slug` | The formatted category string used as a filter in listing queries, or null if unmapped. |
| `suggestions[].count` | The total number of available listings matching the suggestion. |
| `suggestions[].keyword_navigable` | Boolean flag indicating whether the suggestion maps directly to a category filter. |
| `suggestions[].make` | The manufacturer name associated with the suggestion, or null if none is specified. |

### Notes

- If a search prefix does not match any known terms, the API returns an empty `suggestions` array.
- Only suggestions where `keyword_navigable` is true supply a `category_slug` suitable for querying [ironplanet/list-equipment](list-equipment.md).
- Plain keyword suggestions that lack a category or make mapping cannot be used directly for anonymous listing searches.
- Data comes from IronPlanet and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ironplanet/suggest.json`](../../../catalog/models/ironplanet/suggest.json) · Store page: https://www.sandbase.ai/model/ironplanet/suggest
