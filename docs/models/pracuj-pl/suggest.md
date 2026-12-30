# Pracuj.pl Suggest API: pricing, parameters and code examples

`pracuj-pl/suggest` · data API · Pracuj.pl · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pracuj-pl.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pracuj-pl%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To turn a partial or misspelled keyword into the site's canonical job title or skill, or to find the exact city name before searching.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pracuj-pl%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pracuj-pl%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pracuj-pl/suggest", "query": "Warsz"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pracuj-pl/suggest', {'query': 'Warsz'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pracuj-pl/suggest", {
  "query": "Warsz"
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
	result, err := c.Run(ctx, "pracuj-pl/suggest", sandbase.Params{
		"query": "Warsz",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pracuj-pl/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string |  | Kind.  |
| `limit` | number |  | Limit.  |
| `query` | string | yes | Prefix typed so far.  |
| `subservice` | string |  | Keyword suggestions are scoped to a sub-site.  |

## Details

The Pracuj.pl Suggest API provides autocomplete suggestions for job titles, employers, skills, and Polish cities matching a partial search string. It requires a prefix query and optionally accepts parameters to filter by suggestion type, limit the number of returned items, or scope suggestions to a specific subservice. The returned strings match the canonical values recognized by the platform's search endpoints.

### Use cases

- Populate real-time autocomplete dropdowns for job title and skill inputs.
- Resolve partial company names to canonical employer names and identifiers.
- Detect misspelled queries and display spelling correction alternatives to users.
- Standardize city names and location inputs before executing job searches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pracuj-pl/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Warsz"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kind` | string | No | Kind. |
| `limit` | number | No | Limit. |
| `query` | string | Yes | Prefix typed so far. |
| `subservice` | string | No | Keyword suggestions are scoped to a sub-site. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cities": [],
  "country": "PL",
  "employers": [
    {
      "id": 20012599,
      "name": "Tramwaje Warszawskie Sp. z o.o."
    }
  ],
  "job_titles": [
    {
      "id": 22827,
      "name": "Kierownik Warsztatu"
    }
  ],
  "kind": "keyword",
  "observed_at_ms": 1798437213474,
  "query": "Warsz",
  "skills": [],
  "spelling_suggestion": "was"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `country` | Two-letter ISO country code associated with the suggestions (e.g., PL). |
| `employers[].id` | Unique numeric identifier for the suggested employer. |
| `employers[].name` | Official name of the suggested employer. |
| `job_titles[].id` | Unique numeric identifier for the suggested job title. |
| `job_titles[].name` | Canonical name of the suggested job title. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the suggestion data was generated. |
| `query` | The search prefix string submitted in the request. |
| `spelling_suggestion` | Alternative query string suggested by the search engine if the input appears misspelled, or null if none. |

### Notes

- The `kind` parameter determines whether the query searches for keyword entities (employers, titles, skills) or location entities (cities).
- Suggestion lists return empty arrays when no matching entities are found for the requested `kind` and `query`.
- Suggested names from `job_titles[].name` and `cities[]` can be passed directly as search filters into [pracuj-pl/search-offers](search-offers.md).
- Data comes from Pracuj.pl and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pracuj-pl/suggest.json`](../../../catalog/models/pracuj-pl/suggest.json) · Store page: https://www.sandbase.ai/model/pracuj-pl/suggest
