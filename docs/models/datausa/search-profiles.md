# Data USA Search Profiles API: pricing, parameters and code examples

`datausa/search-profiles` · data API · Data USA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/data-usa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=datausa%2Fsearch-profiles#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding Data USA entity IDs, slugs, and profile URLs for US locations, industries, occupations, or universities.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=datausa%2Fsearch-profiles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=datausa%2Fsearch-profiles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "datausa/search-profiles", "query": "California"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('datausa/search-profiles', {'query': 'California'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("datausa/search-profiles", {
  "query": "California"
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
	result, err := c.Run(ctx, "datausa/search-profiles", sandbase.Params{
		"query": "California",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/datausa/search-profiles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum profiles to return (default 10, max 50).  |
| `query` | string | yes | Search query such as California, Software Developers, or MIT.  |
| `dimension` | string |  | Optional dimension or profile filter (e.g. Geography, University, PUMS Occupation).  |

## Details

The Data USA Search Profiles API looks up entity identifiers, profile URLs, and classification details for US geographic regions, occupations, industries, and educational institutions. It requires a text query string and optionally accepts a dimension category and a result limit. You can use the returned IDs and slugs to build profile links or filter dataset queries.

### Use cases

- Resolving a city, county, or state name to its standard Data USA geographic ID.
- Finding specific occupation and industry slugs using plain text job titles or industry names.
- Retrieving profile URLs and identifiers for US colleges and universities.
- Powering autocompletion fields in data dashboards that filter by location or field of study.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/datausa/search-profiles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "California"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dimension` | string | No | Optional dimension or profile filter (e.g. Geography, University, PUMS Occupation). |
| `limit` | number | No | Maximum profiles to return (default 10, max 50). |
| `query` | string | Yes | Search query such as California, Software Developers, or MIT. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 10,
  "items": [
    {
      "dimension": "Geography",
      "hierarchy": "State",
      "id": "04000US06",
      "name": "California",
      "profile": "geo",
      "slug": "california",
      "url": "https://datausa.io/profile/geo/california"
    }
  ],
  "query": "California",
  "source_url": "https://datausa.io/api/search?q=California&limit=10"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | The total number of matching profiles returned in the response. |
| `items[]` | The list of entity profile objects matching the search criteria. |
| `items[].id` | The unique Data USA entity identifier, such as a Census or FIPS code for locations. |
| `items[].name` | The human-readable name of the entity, including state abbreviations for cities and towns. |
| `items[].dimension` | The top-level category of the entity, such as Geography, University, or PUMS Occupation. |
| `items[].hierarchy` | The specific level of classification within the dimension, such as State or Place. |
| `items[].slug` | The URL-safe string representation used in profile paths. |
| `items[].url` | The direct web URL to the entity's profile page on Data USA. |
| `query` | The search string executed for the query. |

### Notes

- The limit parameter controls the number of returned items, defaulting to 10 with a maximum of 50.
- You can narrow matches to a single entity type by passing the dimension parameter (such as Geography or University).
- Identified IDs from search results can be used to filter analytical tables via [datausa/query-data](query-data.md) or browse hierarchies in [datausa/list-members](list-members.md).
- Data comes from Data USA and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/datausa/search-profiles.json`](../../../catalog/models/datausa/search-profiles.json) · Store page: https://www.sandbase.ai/model/datausa/search-profiles
