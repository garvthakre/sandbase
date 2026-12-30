# impots.gouv.fr Search Guidance API: pricing, parameters and code examples

`impots-gouv-fr/search-guidance` · data API · impots.gouv.fr · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/impots-gouv-fr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=impots-gouv-fr%2Fsearch-guidance#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Searching French personal, business, or international tax guidance (TVA, impot sur le revenu, CFE, etc.) on impots.gouv.fr.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=impots-gouv-fr%2Fsearch-guidance#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=impots-gouv-fr%2Fsearch-guidance#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "impots-gouv-fr/search-guidance", "query": "tva"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('impots-gouv-fr/search-guidance', {'query': 'tva'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("impots-gouv-fr/search-guidance", {
  "query": "tva"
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
	result, err := c.Run(ctx, "impots-gouv-fr/search-guidance", sandbase.Params{
		"query": "tva",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/impots-gouv-fr/search-guidance` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based results page number.  |
| `limit` | number |  | Maximum number of results to return from the page.  |
| `query` | string | yes | Search keyword or phrase (e.g. 'tva', 'impot sur le revenu').  |

## Details

The impots.gouv.fr Search Guidance API queries official French tax documentation and returns matching guidance articles. It accepts a search term alongside optional pagination controls like page number and result limit. Results include article titles, summary excerpts, and direct URLs to the tax portal.

### Use cases

- Find official guidance articles on value-added tax (TVA) regulations and rates.
- Retrieve documentation regarding corporate property tax (CFE) requirements for businesses.
- Look up official calculation rules and deduction criteria for French personal income tax.
- Locate administrative procedures and online services related to specific French tax credits or aid programs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/impots-gouv-fr/search-guidance" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "tva"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of results to return from the page. |
| `page` | number | No | 1-based results page number. |
| `query` | string | Yes | Search keyword or phrase (e.g. 'tva', 'impot sur le revenu'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "page": 1,
  "query": "tva",
  "results": [
    {
      "date_label": null,
      "summary": "Si vous êtes éligible, connectez-vous pour effectuer votre demande De quoi ai-je besoin ? de votre dernier avis d'impôt sur les revenus de 2024 (établi en 20...",
      "title": "Demande d'aide de 100 € pour les travailleurs « grands rouleurs",
      "url": "https://cfspart.impots.gouv.fr/ict-zu-api/front/"
    }
  ],
  "total_pages": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | The current 1-based page number of the returned search results. |
| `query` | The search keyword or phrase submitted in the request. |
| `results[]` | An array of guidance articles matching the search query. |
| `results[].date_label` | A display label indicating the publication or update date, or null if not provided. |
| `results[].summary` | A text excerpt or preview describing the contents of the guidance article. |
| `results[].title` | The headline or title of the guidance article. |
| `results[].url` | The absolute URL pointing to the article or online service on the impots.gouv.fr domain. |
| `total_pages` | The total number of result pages available for the query, or null if not calculated. |

### Notes

- Results can be paginated using the 1-based `page` parameter and the `limit` parameter.
- The fields `total_pages` and `results[].date_label` may be null when the search index does not return pagination counts or publication dates.
- To retrieve the full content of an article found via search, use [impots-gouv-fr/get-article](get-article.md).
- Data comes from impots.gouv.fr and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/impots-gouv-fr/search-guidance.json`](../../../catalog/models/impots-gouv-fr/search-guidance.json) · Store page: https://www.sandbase.ai/model/impots-gouv-fr/search-guidance
