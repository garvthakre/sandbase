# Glassdoor Suggest Employers API: pricing, parameters and code examples

`glassdoor/suggest-employers` · data API · Glassdoor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/glassdoor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=glassdoor%2Fsuggest-employers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Glassdoor employers matching a search term. Get autocomplete suggestions including company names, employer IDs, website domains, and logo URLs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=glassdoor%2Fsuggest-employers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=glassdoor%2Fsuggest-employers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "glassdoor/suggest-employers", "term": "google"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('glassdoor/suggest-employers', {'term': 'google'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("glassdoor/suggest-employers", {
  "term": "google"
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
	result, err := c.Run(ctx, "glassdoor/suggest-employers", sandbase.Params{
		"term": "google",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/glassdoor/suggest-employers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `term` | string | yes | Employer name or prefix, e.g. "google". Must contain a non-whitespace character.  |

## Details

This API provides employer autocomplete suggestions matching a search term from Glassdoor. It accepts a company name or prefix string and returns matching employers with their identifiers, full names, short names, logo URLs, and website domains.

### Use cases

- Resolve user-entered company text into a verified Glassdoor employer ID.
- Obtain employer IDs to filter job listings in the [glassdoor/search-jobs](search-jobs.md) API.
- Implement a company name autocomplete dropdown in search interfaces.
- Fetch official company website domains and logo image URLs for company profile displays.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/glassdoor/suggest-employers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"term": "google"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `term` | string | Yes | Employer name or prefix, e.g. "google". Must contain a non-whitespace character. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "employers": [
    {
      "id": 9079,
      "logo_url": "https://media.glassdoor.com/sqlm/9079/google-squarelogo-1441130773284.png",
      "name": "Google Inc.",
      "short_name": "Google",
      "website": "www.google.com"
    }
  ],
  "observed_at_ms": 1797150586756,
  "source_url": "https://www.glassdoor.com/autocomplete/employers?term=google",
  "term": "google"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `employers[]` | List of employer objects matching the queried search term. |
| `employers[].id` | The unique numerical identifier for the employer on Glassdoor. |
| `employers[].logo_url` | URL pointing to the employer's square logo image. |
| `employers[].name` | The full legal or registered name of the employer. |
| `employers[].short_name` | The common or abbreviated brand name of the employer. |
| `employers[].website` | The primary website domain or address for the employer. |
| `observed_at_ms` | Unix timestamp in milliseconds when the autocomplete response was observed. |
| `source_url` | The Glassdoor endpoint URL used to retrieve the suggestion results. |
| `term` | The search term or prefix evaluated in the request. |

### Notes

- The 'term' parameter requires at least one non-whitespace character.
- If no matching companies are found for the search term, the 'employers' array returns empty.
- Resolved employer IDs can be used to scope job queries in [glassdoor/search-jobs](search-jobs.md).
- Data comes from Glassdoor and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/glassdoor/suggest-employers.json`](../../../catalog/models/glassdoor/suggest-employers.json) · Store page: https://www.sandbase.ai/model/glassdoor/suggest-employers
