# Just Join IT Suggest API: pricing, parameters and code examples

`justjoin-it/suggest` · data API · Just Join IT · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/just-join-it.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=justjoin-it%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a free-text idea into the titles, skills or employers the site knows before calling search_offers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=justjoin-it%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=justjoin-it%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "justjoin-it/suggest", "query": "data engineer"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('justjoin-it/suggest', {'query': 'data engineer'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("justjoin-it/suggest", {
  "query": "data engineer"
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
	result, err := c.Run(ctx, "justjoin-it/suggest", sandbase.Params{
		"query": "data engineer",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/justjoin-it/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Query.  |
| `categories` | array |  | Restrict to category keys; the API then adds offer counts.  |

## Details

This endpoint returns autocomplete search suggestions, including matching job titles, company names, and skills recognized by the platform. It takes a free-text search query and an optional list of category filters to return active offer counts.

### Use cases

- Populate an interactive search autocomplete dropdown as a user types into a job search input.
- Resolve free-text user queries into standardized job titles or employer names before querying search endpoints.
- Check whether a specific skill or technology keyword is indexed in the platform taxonomy.
- Map rough company search keywords to official company entity names.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/justjoin-it/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "data engineer"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `categories` | array<string> | No | Restrict to category keys; the API then adds offer counts. |
| `query` | string | Yes | Query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [],
  "companies": [
    {
      "offer_count": null,
      "value": "NTT DATA Business Solutions"
    }
  ],
  "count": 14,
  "observed_at_ms": 1798441617939,
  "query": "data engineer",
  "skills": [],
  "source": "justjoin.it",
  "source_url": "https://justjoin.it/api/candidate-api/offers/suggest?search=data+engineer",
  "titles": [
    {
      "offer_count": null,
      "value": "Senior Data Engineer"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The search term submitted in the request. |
| `count` | The total number of suggestion items returned across titles, companies, and skills. |
| `titles[].value` | The suggested job title matching the search query. |
| `titles[].offer_count` | The number of active job listings for the title, or null when category filters are omitted. |
| `companies[].value` | The suggested company name matching the search query. |
| `companies[].offer_count` | The number of active job listings for the company, or null when category filters are omitted. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the suggestion data was generated. |

### Notes

- Pass category slugs into the `categories` array parameter to populate numerical values for `offer_count` fields instead of `null`.
- Use normalized output values from `titles` or `companies` to filter listings in [justjoin-it/search-offers](search-offers.md).
- Empty arrays are returned for `skills`, `titles`, or `companies` when no taxonomy matches exist for the given query.
- Data comes from Just Join IT and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/justjoin-it/suggest.json`](../../../catalog/models/justjoin-it/suggest.json) · Store page: https://www.sandbase.ai/model/justjoin-it/suggest
