# SEC Investment Adviser Public Disclosure Suggest Locations API: pricing, parameters and code examples

`adviserinfo-sec/suggest-locations` · data API · SEC Investment Adviser Public Disclosure · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sec-investment-adviser-public-disclosure.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adviserinfo-sec%2Fsuggest-locations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a partial city name to the exact `city`/`state` pair the search functions accept.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adviserinfo-sec%2Fsuggest-locations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adviserinfo-sec%2Fsuggest-locations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adviserinfo-sec/suggest-locations", "text": "Bost"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adviserinfo-sec/suggest-locations', {'text': 'Bost'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adviserinfo-sec/suggest-locations", {
  "text": "Bost"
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
	result, err := c.Run(ctx, "adviserinfo-sec/suggest-locations", sandbase.Params{
		"text": "Bost",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adviserinfo-sec/suggest-locations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `text` | string | yes | Prefix typed in the City, State / ZIP box, e.g. `Bost`.  |
| `limit` | number |  | Maximum suggestions (default 10).  |

## Details

The SEC Investment Adviser Public Disclosure Suggest Locations API provides location autocomplete suggestions for city and state combinations based on a search prefix. It accepts a partial text query and an optional result limit, returning standardized city names and state codes.

### Use cases

- Populate real-time autocomplete suggestions in search input forms for city and state entries.
- Resolve partial user input into standardized city and state pairs for querying firm records.
- Normalize location text prior to calling downstream search endpoints.
- Validate city and state pairs against standard Investment Adviser Public Disclosure geographic values.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adviserinfo-sec/suggest-locations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text": "Bost"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum suggestions (default 10). |
| `text` | string | Yes | Prefix typed in the City, State / ZIP box, e.g. `Bost`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798441270515,
  "source_url": "https://api.adviserinfo.sec.gov/search/locations?query=Bost&results=10",
  "suggestions": [
    {
      "city": "BOSTIC",
      "display": "BOSTIC, NC",
      "state": "NC",
      "value": "BOSTIC, NC"
    }
  ],
  "text": "Bost",
  "total": 42
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds recording when the location data was retrieved. |
| `source_url` | Full upstream URL used to query the location suggestions. |
| `suggestions[]` | Array of location suggestion objects matching the provided prefix. |
| `suggestions[].city` | Uppercase standardized city name. |
| `suggestions[].state` | Two-letter US state abbreviation code. |
| `suggestions[].display` | Formatted string combining the city and state code for display purposes. |
| `suggestions[].value` | Normalized city and state string used as a value in location search filters. |
| `text` | Input prefix string that was evaluated for suggestions. |
| `total` | Total count of matching locations found across the database. |

### Notes

- The `limit` parameter defines the maximum number of items returned in `suggestions[]` and defaults to 10.
- Output values can be passed directly into the location parameters of [adviserinfo-sec/search-firms](search-firms.md) or [adviserinfo-sec/search-individuals](search-individuals.md).
- City names are returned in standardized uppercase formatting with two-letter state abbreviations.
- Data comes from SEC Investment Adviser Public Disclosure and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adviserinfo-sec/suggest-locations.json`](../../../catalog/models/adviserinfo-sec/suggest-locations.json) · Store page: https://www.sandbase.ai/model/adviserinfo-sec/suggest-locations
