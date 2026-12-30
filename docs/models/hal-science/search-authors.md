# HAL Open Archive Search Authors API: pricing, parameters and code examples

`hal-science/search-authors` · data API · HAL Open Archive · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hal-open-archive.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hal-science%2Fsearch-authors#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use when resolving researcher names, idHAL handles, or ORCID IDs in HAL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hal-science%2Fsearch-authors#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hal-science%2Fsearch-authors#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hal-science/search-authors", "query": "Lecun"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hal-science/search-authors', {'query': 'Lecun'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hal-science/search-authors", {
  "query": "Lecun"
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
	result, err := c.Run(ctx, "hal-science/search-authors", sandbase.Params{
		"query": "Lecun",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hal-science/search-authors` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of author records to return (1-50). Defaults to 10.  |
| `query` | string | yes | Author name or identifier query.  |
| `start` | number |  | Zero-based offset. Defaults to 0.  |

## Details

This API searches the HAL Open Archive author registry and returns matching researcher records, including full names, internal HAL author document IDs, and linked identifiers such as idHAL and ORCID. Requests require a text query matching an author name or identifier, with optional parameters for pagination offset and page size.

### Use cases

- Resolve author name variations to specific HAL author identifiers prior to bibliographic searches.
- Retrieve linked ORCID identifiers associated with a researcher's HAL profile.
- Disambiguate researchers sharing identical surnames in French research repositories.
- Power author search and autocomplete features within academic reference management tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hal-science/search-authors" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Lecun"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of author records to return (1-50). Defaults to 10. |
| `query` | string | Yes | Author name or identifier query. |
| `start` | number | No | Zero-based offset. Defaults to 0. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": null,
  "items": [
    {
      "docid": "179641-0",
      "first_name": "Y.",
      "full_name": "Y. Lecun",
      "id_hal": null,
      "last_name": "Lecun",
      "orcid_id": null,
      "status": "INCOMING"
    }
  ],
  "limit": 10,
  "query": "Lecun",
  "start": 0,
  "total_found": 4
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_found` | Total number of author records matching the search query across all pages. |
| `start` | Zero-based offset index used for the current page of results. |
| `limit` | Maximum number of author records returned in the response. |
| `items[].docid` | Unique HAL identifier string for the author reference record. |
| `items[].full_name` | Full display name of the author as cataloged in HAL. |
| `items[].first_name` | Given name or initial of the author. |
| `items[].last_name` | Family name of the author. |
| `items[].id_hal` | Unique idHAL identifier handle, or null if the author record is not linked to an idHAL profile. |
| `items[].orcid_id` | Author's ORCID identifier string, or null if unavailable. |
| `items[].status` | Validation or ingestion status of the author entry (for example, "INCOMING"). |

### Notes

- Pagination is controlled using the `start` offset and `limit` parameters, where `limit` accepts values between 1 and 50 (defaults to 10).
- Identifiers like `id_hal` and `orcid_id` return `null` if the author record has not been validated or linked to an active user account.
- To search for scientific publications authored by a resolved researcher, use [hal-science/search-documents](search-documents.md).
- Data comes from HAL Open Archive and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hal-science/search-authors.json`](../../../catalog/models/hal-science/search-authors.json) · Store page: https://www.sandbase.ai/model/hal-science/search-authors
