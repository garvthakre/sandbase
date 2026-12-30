# Federal Register Suggested Searches API: pricing, parameters and code examples

`federalregister/suggested-searches` · data API · Federal Register · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-register.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=federalregister%2Fsuggested-searches#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discovering well-defined regulatory topics (airworthiness directives, broadband policy, ...) and the filters the site uses for them.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=federalregister%2Fsuggested-searches#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=federalregister%2Fsuggested-searches#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "federalregister/suggested-searches", "slug": "airworthiness-directives"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('federalregister/suggested-searches', {'slug': 'airworthiness-directives'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("federalregister/suggested-searches", {
  "slug": "airworthiness-directives"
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
	result, err := c.Run(ctx, "federalregister/suggested-searches", sandbase.Params{
		"slug": "airworthiness-directives",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/federalregister/suggested-searches` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string |  | One suggested search by slug (`airworthiness-directives`). Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |
| `section` | string |  | List the curated searches of one section.  |

## Details

This API returns curated Federal Register search topics, their associated query parameters, and topic descriptions. Queries take either a topic-specific slug or a broader section identifier to filter curated searches.

### Use cases

- Retrieve standardized search conditions and agency IDs for defined regulatory topics.
- Discover curated search queries grouped under specific sections like science and technology.
- Extract pre-defined keyword filters and agency codes to pass to document search endpoints.
- Generate links to official Federal Register search views for pre-built topic queries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/federalregister/suggested-searches" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "airworthiness-directives"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `section` | string | No | List the curated searches of one section. |
| `slug` | string | No | One suggested search by slug (`airworthiness-directives`). Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "observed_at_ms": 1798442568695,
  "searches": [
    {
      "description": "The Federal Aviation Administration of the Department of Transportation issues final rule Airworthiness Directives (AD) to notify owners and operators of cer...",
      "documents_in_last_year": null,
      "documents_with_open_comment_periods": null,
      "position": null,
      "search_conditions": {
        "agency_ids": [
          159
        ],
        "term": "\"airworthiness directives\""
      },
      "section": "science-and-technology",
      "slug": "airworthiness-directives",
      "title": "Airworthiness Directives",
      "url": "https://www.federalregister.gov/documents/search/suggested/airworthiness-directives"
    }
  ],
  "source_url": "https://www.federalregister.gov/api/v1/suggested_searches/airworthiness-directives"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of suggested searches returned in the response. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the record was observed. |
| `searches[].slug` | The hyphen-separated identifier for the curated search topic. |
| `searches[].title` | The plain-text display title of the curated search topic. |
| `searches[].section` | The category or section slug that groups this suggested search. |
| `searches[].description` | A summary explaining the scope and regulatory context of the topic. |
| `searches[].search_conditions` | Key-value map containing the query parameters, such as search terms and agency IDs, used to perform the search. |
| `searches[].url` | Direct URL to the curated search results page on the Federal Register website. |
| `source_url` | The origin URL for the queried suggested searches endpoint. |

### Notes

- The slug parameter must match the hyphen-separated format ^[a-z0-9]+(-[a-z0-9]+)*$.
- Fields such as documents_in_last_year, documents_with_open_comment_periods, and position may return null.
- The search conditions returned in searches[].search_conditions can be supplied directly to [federalregister/search-documents](search-documents.md).
- Data comes from Federal Register and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/federalregister/suggested-searches.json`](../../../catalog/models/federalregister/suggested-searches.json) · Store page: https://www.sandbase.ai/model/federalregister/suggested-searches
