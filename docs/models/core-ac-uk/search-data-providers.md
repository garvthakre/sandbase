# CORE Open Access Research Search Data Providers API: pricing, parameters and code examples

`core-ac-uk/search-data-providers` · data API · CORE Open Access Research · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/core-open-access-research.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=core-ac-uk%2Fsearch-data-providers#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use when finding institutional repositories, OAI-PMH endpoints, or data provider IDs in CORE.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=core-ac-uk%2Fsearch-data-providers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=core-ac-uk%2Fsearch-data-providers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "core-ac-uk/search-data-providers", "query": "harvard"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('core-ac-uk/search-data-providers', {'query': 'harvard'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("core-ac-uk/search-data-providers", {
  "query": "harvard"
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
	result, err := c.Run(ctx, "core-ac-uk/search-data-providers", sandbase.Params{
		"query": "harvard",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/core-ac-uk/search-data-providers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of providers to return (1-50). Defaults to 10.  |
| `query` | string | yes | Repository or institution name query.  |
| `offset` | number |  | Zero-based offset. Defaults to 0.  |

## Details

This API searches academic repositories, university archives, and open-access data providers indexed by CORE. It accepts a search query string for an institution or repository name, with optional pagination controls. Returned results contain data provider records with URLs, contact information, and institutional metadata.

### Use cases

- Discovering OAI-PMH harvesting endpoints for university open-access repositories.
- Looking up the CORE data provider ID associated with a specific academic institution.
- Finding contact emails and public homepages for institutional research archives.
- Identifying indexed open-access repositories operating within a specific institution.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/core-ac-uk/search-data-providers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "harvard"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of providers to return (1-50). Defaults to 10. |
| `offset` | number | No | Zero-based offset. Defaults to 0. |
| `query` | string | Yes | Repository or institution name query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": null,
  "items": [
    {
      "country_code": "US",
      "email": "osc@harvard.edu",
      "homepage_url": "https://dash.harvard.edu",
      "id": 660,
      "institution_name": "Harvard University",
      "name": "Harvard University - DASH",
      "oai_pmh_url": "https://dash.harvard.edu/server/oai/request",
      "provider_type": "REPOSITORY",
      "ror_id": null
    }
  ],
  "limit": 10,
  "offset": 0,
  "query": "harvard",
  "total_hits": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | Unique integer identifier for the data provider within CORE. |
| `items[].name` | Public name of the repository or data provider. |
| `items[].institution_name` | Name of the parent university or organization managing the repository. |
| `items[].country_code` | Two-letter ISO country code where the provider is located. |
| `items[].homepage_url` | URL pointing to the public homepage of the repository. |
| `items[].oai_pmh_url` | Base URL for the provider's OAI-PMH metadata harvesting service. |
| `items[].provider_type` | Classification of the data provider, such as REPOSITORY. |
| `items[].email` | Contact email address associated with repository operations. |
| `total_hits` | Total count of data providers matching the search query. |

### Notes

- Pagination is configured via the zero-based `offset` and `limit` parameters, where `limit` accepts values from 1 to 50 and defaults to 10.
- Identifiers such as `ror_id` and pagination cursors like `continuation` may return null if no value is assigned.
- Retrieve full metadata for a specific repository ID using [core-ac-uk/get-data-provider](get-data-provider.md).
- Data comes from CORE Open Access Research and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/core-ac-uk/search-data-providers.json`](../../../catalog/models/core-ac-uk/search-data-providers.json) · Store page: https://www.sandbase.ai/model/core-ac-uk/search-data-providers
