# Priority Pass lounge directory, List Country Airports API: pricing, parameters and code examples

`prioritypass/list-country-airports` · data API · Priority Pass lounge directory, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/priority-pass-lounge-directory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prioritypass%2Flist-country-airports#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate the airports of a country before listing lounges per airport.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prioritypass%2Flist-country-airports#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prioritypass%2Flist-country-airports#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prioritypass/list-country-airports", "country_slug": "united-kingdom"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prioritypass/list-country-airports', {'country_slug': 'united-kingdom'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prioritypass/list-country-airports", {
  "country_slug": "united-kingdom"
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
	result, err := c.Run(ctx, "prioritypass/list-country-airports", sandbase.Params{
		"country_slug": "united-kingdom",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prioritypass/list-country-airports` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string |  | Site locale prefix; default en-GB.  |
| `country_slug` | string | yes | Country slug from the site URL, e.g. united-kingdom. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |

## Details

This API lists all airports in a given country that are indexed by Priority Pass. It requires a lowercase hyphenated country slug, such as 'united-kingdom', along with an optional locale identifier. Each entry includes airport names, IATA codes, geographic metadata, and site URL slugs.

### Use cases

- Discover all airport slugs for a target country prior to querying individual lounge listings.
- Map IATA airport codes to their corresponding Priority Pass country and airport URLs.
- Audit whether Priority Pass lists serviceable lounge locations for specific regional airports.
- Build country-level navigation menus for travel planning and lounge-access tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prioritypass/list-country-airports" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"country_slug": "united-kingdom"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country_slug` | string | Yes | Country slug from the site URL, e.g. united-kingdom. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |
| `locale` | string | No | Site locale prefix; default en-GB. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "airports": [
    {
      "airport_slug": "aberdeen",
      "city": "Aberdeen",
      "country": "United Kingdom",
      "country_slug": "united-kingdom",
      "iata": "ABZ",
      "name": "Aberdeen",
      "serviceable": true,
      "url": "https://www.prioritypass.com/en-GB/lounges/united-kingdom/aberdeen"
    }
  ],
  "count": 29,
  "country": "United Kingdom",
  "country_slug": "united-kingdom",
  "locale": "en-GB",
  "observed_at_ms": 1798473129735,
  "source_url": "https://www.prioritypass.com/en-GB/lounges/united-kingdom"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `airports[]` | List of airport objects recorded for the requested country. |
| `airports[].airport_slug` | Lowercase hyphenated identifier for the airport used in directory paths. |
| `airports[].city` | Name of the primary city served by the airport. |
| `airports[].iata` | Three-letter IATA code representing the airport. |
| `airports[].name` | Display name of the airport. |
| `airports[].serviceable` | Boolean flag indicating whether Priority Pass currently provides services or lounges at this airport. |
| `airports[].url` | Full web URL to the airport's lounge directory page. |
| `count` | Total number of airports returned for the specified country. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the data was captured. |
| `source_url` | Full source URL for the country's lounge directory page. |

### Notes

- The country_slug parameter must match the lowercase hyphenated format used in web paths, such as 'united-states-of-america' or 'germany'.
- Use the returned airport_slug and country_slug with [prioritypass/list-airport-lounges](list-airport-lounges.md) to fetch specific lounges for an airport.
- If not specified, the locale parameter defaults to 'en-GB'.
- Data comes from Priority Pass lounge directory, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prioritypass/list-country-airports.json`](../../../catalog/models/prioritypass/list-country-airports.json) · Store page: https://www.sandbase.ai/model/prioritypass/list-country-airports
