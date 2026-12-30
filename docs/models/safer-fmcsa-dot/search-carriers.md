# FMCSA SAFER and SMS carrier registry Search Carriers API: pricing, parameters and code examples

`safer-fmcsa-dot/search-carriers` · data API · FMCSA SAFER and SMS carrier registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fmcsa-safer-and-sms-carrier-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=safer-fmcsa-dot%2Fsearch-carriers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You know (part of) a motor carrier's name and need its USDOT number before calling get_carrier_snapshot, get_sms_overview or get_sms_safety_records.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=safer-fmcsa-dot%2Fsearch-carriers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=safer-fmcsa-dot%2Fsearch-carriers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "safer-fmcsa-dot/search-carriers", "name": "Unsafe Driving"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('safer-fmcsa-dot/search-carriers', {'name': 'Unsafe Driving'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("safer-fmcsa-dot/search-carriers", {
  "name": "Unsafe Driving"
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
	result, err := c.Run(ctx, "safer-fmcsa-dot/search-carriers", sandbase.Params{
		"name": "Unsafe Driving",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/safer-fmcsa-dot/search-carriers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string | yes | Text contained in the carrier's legal or DBA name (case-insensitive; the site adds its own wildcards).  |

## Details

This API searches the FMCSA SAFER database for motor carriers matching a specified legal name or DBA. It requires a text string via the name parameter and returns matching carriers along with their USDOT numbers, locations, and snapshot URLs. It is typically used to identify a carrier's USDOT number for subsequent record lookups.

### Use cases

- Find a carrier's USDOT number when only their legal or DBA business name is known.
- Resolve entity names before querying [safer-fmcsa-dot/get-carrier-snapshot](get-carrier-snapshot.md) for detailed company profiles.
- Identify matching carriers by city and state when dealing with common business names.
- Obtain verified identifiers before retrieving safety performance metrics in [safer-fmcsa-dot/get-sms-overview](get-sms-overview.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/safer-fmcsa-dot/search-carriers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Unsafe Driving"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes | Text contained in the carrier's legal or DBA name (case-insensitive; the site adds its own wildcards). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 0,
  "observed_at_ms": 1798437112798,
  "query": "Unsafe Driving",
  "results": [],
  "source_url": "https://safer.fmcsa.dot.gov/keywordx.asp?searchstring=*Unsafe+Driving*&SEARCHTYPE=",
  "truncated": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of carrier records returned in the results array. |
| `observed_at_ms` | The timestamp indicating when the search query was processed, in Unix epoch milliseconds. |
| `query` | The original name search string submitted in the request. |
| `results` | The list of carrier matches containing identifiers, locations, and snapshot links. |
| `source_url` | The direct FMCSA SAFER URL generated to perform the keyword search. |
| `truncated` | A boolean flag indicating whether the results were capped at the 500-match maximum limit. |

### Notes

- Searches are case-insensitive and automatically include wildcards around the submitted string.
- The upstream registry returns a maximum of 500 matches without pagination; narrow your search string if truncated is true.
- Queries with no matching entities return a successful response with an empty results array and a count of 0.
- Use the discovered USDOT numbers to retrieve detailed profiles via [safer-fmcsa-dot/get-carrier-snapshot](get-carrier-snapshot.md).
- Data comes from FMCSA SAFER and SMS carrier registry and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/safer-fmcsa-dot/search-carriers.json`](../../../catalog/models/safer-fmcsa-dot/search-carriers.json) · Store page: https://www.sandbase.ai/model/safer-fmcsa-dot/search-carriers
