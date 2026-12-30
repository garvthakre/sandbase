# Priority Pass lounge directory, Search Airports API: pricing, parameters and code examples

`prioritypass/search-airports` · data API · Priority Pass lounge directory, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/priority-pass-lounge-directory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prioritypass%2Fsearch-airports#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn an airport or city name into country_slug and airport_slug before listing lounges.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prioritypass%2Fsearch-airports#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prioritypass%2Fsearch-airports#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prioritypass/search-airports", "term": "london"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prioritypass/search-airports', {'term': 'london'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prioritypass/search-airports", {
  "term": "london"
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
	result, err := c.Run(ctx, "prioritypass/search-airports", sandbase.Params{
		"term": "london",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prioritypass/search-airports` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `term` | string | yes | Airport or city name fragment, at least two non-blank characters (the site's own box requires three).  |
| `locale` | string |  | Site locale prefix; default en-GB.  |

## Details

This API searches for airports matching a given city or airport name query. It requires a text search term and an optional locale prefix, returning up to 10 matching airport records with geographic details, IATA codes, and URL slugs.

### Use cases

- Powering an autocomplete dropdown in a travel booking or lounge discovery interface.
- Resolving ambiguous city names into a list of specific airports and their 3-letter IATA codes.
- Obtaining the country_slug and airport_slug required to query lounge inventories.
- Generating direct links to Priority Pass airport lounge directory pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prioritypass/search-airports" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"term": "london"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Site locale prefix; default en-GB. |
| `term` | string | Yes | Airport or city name fragment, at least two non-blank characters (the site's own box requires three). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "airports": [
    {
      "airport_slug": "london-city",
      "city": "London",
      "country": "United Kingdom",
      "country_slug": "united-kingdom",
      "iata": "LCY",
      "name": "London City",
      "url": "https://www.prioritypass.com/en-GB/lounges/united-kingdom/london-city"
    }
  ],
  "count": 10,
  "locale": "en-GB",
  "observed_at_ms": 1798473130172,
  "source_url": "https://www.prioritypass.com/api/inventoryloungesearchNpd?term=london&locale=en-GB",
  "term": "london"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `airports[]` | List of airport objects matching the search query. |
| `airports[].airport_slug` | URL-safe slug identifier for the airport. |
| `airports[].city` | Name of the city served by the airport. |
| `airports[].country` | Full name of the country where the airport is located. |
| `airports[].country_slug` | URL-safe slug identifier for the country. |
| `airports[].iata` | Three-letter IATA airport code. |
| `airports[].name` | Display name of the airport. |
| `airports[].url` | Full URL to the airport's lounge directory page on Priority Pass. |
| `count` | Total number of airport results returned in the response array. |

### Notes

- The search term must contain at least two non-blank characters; queries with no matches return an empty airports list.
- Responses return a maximum of approximately 10 records and do not support pagination.
- The returned country_slug and airport_slug can be passed directly to [prioritypass/list-airport-lounges](list-airport-lounges.md).
- Data comes from Priority Pass lounge directory, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prioritypass/search-airports.json`](../../../catalog/models/prioritypass/search-airports.json) · Store page: https://www.sandbase.ai/model/prioritypass/search-airports
