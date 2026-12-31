# JLCPCB Part Suggestions API: pricing, parameters and code examples

`jlcpcb/suggest-parts` · data API · JLCPCB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jlcpcb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jlcpcb%2Fsuggest-parts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Expand a partial part number or keyword before a search.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jlcpcb%2Fsuggest-parts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jlcpcb%2Fsuggest-parts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jlcpcb/suggest-parts", "keyword": "STM32F1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jlcpcb/suggest-parts', {'keyword': 'STM32F1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jlcpcb/suggest-parts", {
  "keyword": "STM32F1"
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
	result, err := c.Run(ctx, "jlcpcb/suggest-parts", sandbase.Params{
		"keyword": "STM32F1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jlcpcb/suggest-parts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `keyword` | string | yes | Keyword.  |

## Details

The JLCPCB Parts Suggest Parts API returns search-box autocomplete recommendations, including part number queries, category suggestions, and manufacturer suggestions based on an input string. It requires a single JSON parameter, keyword, containing the partial part number or search term.

### Use cases

- Populate a real-time autocomplete dropdown as users type part numbers into a component search field.
- Normalize user-typed part prefixes into valid manufacturer part numbers before running a search query.
- Expand vague or incomplete electronics component names to guide user catalog navigation.
- Resolve user typos by proposing the top suggested part number queries from the catalog index.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jlcpcb/suggest-parts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "STM32F1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Keyword. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [],
  "count": 10,
  "keyword": "STM32F1",
  "manufacturers": [],
  "observed_at_ms": 1797167833799,
  "suggestions": [
    {
      "query": "stm32f103c8t6",
      "text": "[jlcsmt]-stm32f103c8t6"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `keyword` | The exact input search prefix or keyword submitted in the request. |
| `count` | The total number of suggested completions returned in the suggestions list. |
| `observed_at_ms` | The timestamp when the suggestion data was captured, measured in Unix epoch milliseconds. |
| `categories` | An array of category suggestions matching the keyword prefix, empty if none match. |
| `manufacturers` | An array of manufacturer names matching the keyword prefix, empty if none match. |
| `suggestions[]` | A list of individual part and query suggestions returned for the keyword. |
| `suggestions[].query` | The lower-cased search query string to use for downstream part lookups. |
| `suggestions[].text` | The display label for the suggestion, which may include source prefixes such as [jlcsmt]-. |

### Notes

- All suggestions[].query values are returned in lowercase regardless of the casing supplied in the keyword input.
- The categories and manufacturers arrays return empty lists when the provided keyword matches part numbers rather than broader catalog taxonomies.
- Use the resulting query values with [jlcpcb/search-parts](search-parts.md) to retrieve full component inventory and parameter details.
- Data comes from JLCPCB Parts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jlcpcb/suggest-parts.json`](../../../catalog/models/jlcpcb/suggest-parts.json) · Store page: https://www.sandbase.ai/model/jlcpcb/suggest-parts
