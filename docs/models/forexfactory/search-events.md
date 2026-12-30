# Forex Factory Search Events API: pricing, parameters and code examples

`forexfactory/search-events` · data API · Forex Factory · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/forex-factory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=forexfactory%2Fsearch-events#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Forex Factory indicators by name fragment with a text query. Retrieve matching series identifiers, slugs, impact levels, and page URLs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=forexfactory%2Fsearch-events#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=forexfactory%2Fsearch-events#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "forexfactory/search-events", "query": "cpi"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('forexfactory/search-events', {'query': 'cpi'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("forexfactory/search-events", {
  "query": "cpi"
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
	result, err := c.Run(ctx, "forexfactory/search-events", sandbase.Params{
		"query": "cpi",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/forexfactory/search-events` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Indicator name fragment, e.g. `cpi`, `nonfarm`, `rate decision`.  |

## Details

This API searches Forex Factory calendar indicators by name fragment and returns matching indicator series. Each result includes the series base identifier (`ebase_id`), slug, impact level, and solo page URL. It requires a single text search string passed in the `query` parameter.

### Use cases

- Resolve an indicator name like 'cpi' or 'nonfarm' to its canonical indicator series ID.
- Power autocomplete and search inputs in economic calendar interfaces.
- Find an indicator's URL slug and baseline impact rating before querying its releases.
- Map user-entered search terms to structured series parameters for downstream event filtering.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/forexfactory/search-events" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "cpi"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Indicator name fragment, e.g. `cpi`, `nonfarm`, `rate decision`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1797167825693,
  "query": "cpi",
  "result_count": 15,
  "results": [
    {
      "ebase_id": 79,
      "impact": "high",
      "name": "US Core CPI m/m",
      "slug": "us-core-cpi-mm",
      "solo_url": "https://www.forexfactory.com/calendar/79-us-core-cpi-mm"
    }
  ],
  "source_url": "https://www.forexfactory.com/calendar/search?solo=1&q=cpi"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds when the search request was executed. |
| `query` | The search string submitted in the request. |
| `result_count` | Total number of indicator series matching the search query. |
| `results[].ebase_id` | Unique integer identifier for the economic indicator series. |
| `results[].impact` | Expected market volatility rating for the series, such as 'high'. |
| `results[].name` | Full display name of the economic indicator. |
| `results[].slug` | URL-safe slug representing the indicator series. |
| `results[].solo_url` | Direct URL to the indicator's series page on Forex Factory. |
| `source_url` | The Forex Factory search URL queried to generate the results. |

### Notes

- Matches are performed against indicator names and return series-level metadata rather than individual scheduled releases.
- Results do not include individual release `event_id` values; use [forexfactory/list-events](list-events.md) to find specific dates and release occurrences.
- The returned `ebase_id` values can be used to pull past data for a specific indicator using [forexfactory/event-history](event-history.md).
- Data comes from Forex Factory and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/forexfactory/search-events.json`](../../../catalog/models/forexfactory/search-events.json) · Store page: https://www.sandbase.ai/model/forexfactory/search-events
