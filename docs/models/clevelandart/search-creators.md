# Cleveland Museum of Art Open Access Search Creators API: pricing, parameters and code examples

`clevelandart/search-creators` · data API · Cleveland Museum of Art Open Access · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cleveland-museum-of-art-open-access.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=clevelandart%2Fsearch-creators#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Find artist biographies, nationalities, and lifespans in the Cleveland Museum of Art collection.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=clevelandart%2Fsearch-creators#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=clevelandart%2Fsearch-creators#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "clevelandart/search-creators"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('clevelandart/search-creators', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("clevelandart/search-creators", {});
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
	result, err := c.Run(ctx, "clevelandart/search-creators", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/clevelandart/search-creators` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string |  | Creator name substring, e.g. Monet.  |
| `skip` | number |  | Skip.  |
| `limit` | number |  | Limit.  |
| `nationality` | string |  | Creator nationality, e.g. French.  |
| `continuation` | string |  | Continuation.  |

## Details

This API searches and returns creator records from the Cleveland Museum of Art collection, including biographical summaries, nationalities, and lifespans. It accepts optional filter parameters such as creator name substrings and nationalities, along with pagination controls.

### Use cases

- Look up birth and death years for specific artists in museum collections.
- Retrieve textual biographies of creators to display alongside artwork profiles.
- Filter creators by nationality to analyze regional art historical representation.
- Implement artist name autocomplete and search functionality in cultural apps.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/clevelandart/search-creators" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Continuation. |
| `limit` | number | No | Limit. |
| `name` | string | No | Creator name substring, e.g. Monet. |
| `nationality` | string | No | Creator nationality, e.g. French. |
| `skip` | number | No | Skip. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "biography": null,
      "birth_year": "1892",
      "death_year": "1978",
      "description": "Guido Cadorin (Italian, 1892–1978)",
      "id": 24407,
      "name": "Guido Cadorin",
      "nationality": "Italian"
    }
  ],
  "limit": 10,
  "skip": 0,
  "source_url": "https://openaccess-api.clevelandart.org/api/creators/?limit=10&skip=0",
  "total": 9261
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of creator records matching the search criteria. |
| `items[].id` | Unique numeric identifier for the creator. |
| `items[].name` | Full name of the creator. |
| `items[].nationality` | Nationality or cultural affiliation of the creator. |
| `items[].birth_year` | Birth year of the creator represented as a string, or null if unknown. |
| `items[].death_year` | Death year of the creator represented as a string, or null if unknown or if the creator is living. |
| `items[].description` | Summary string containing the creator's name, nationality, and lifespan. |
| `items[].biography` | Biographical text about the creator, or null if no biography is recorded. |
| `total` | Total number of creators matching the search query. |

### Notes

- Results can be paginated using the `skip` and `limit` parameters, or navigated using `continuation` tokens.
- The `name` parameter accepts partial substrings to locate artists without requiring exact full names.
- Creator IDs discovered through this search can be referenced when exploring museum items via [clevelandart/search-artworks](search-artworks.md).
- Data comes from Cleveland Museum of Art Open Access and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/clevelandart/search-creators.json`](../../../catalog/models/clevelandart/search-creators.json) · Store page: https://www.sandbase.ai/model/clevelandart/search-creators
