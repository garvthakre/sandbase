# State Bar of California Attorney Search List Search Options API: pricing, parameters and code examples

`apps-calbar-ca/list-search-options` · data API · State Bar of California Attorney Search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/state-bar-of-california-attorney-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apps-calbar-ca%2Flist-search-options#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before a structured search_attorneys call when you need a county, specialty, language or practice-area code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apps-calbar-ca%2Flist-search-options#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apps-calbar-ca%2Flist-search-options#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apps-calbar-ca/list-search-options"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apps-calbar-ca/list-search-options', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apps-calbar-ca/list-search-options", {});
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
	result, err := c.Run(ctx, "apps-calbar-ca/list-search-options", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apps-calbar-ca/list-search-options` with the body above minus `model`.

## Details

This endpoint returns reference option lists used by the State Bar of California attorney search, including codes and labels for counties, districts, languages, certified legal specialties, practice areas, and states. It requires no request parameters. Call this endpoint to retrieve valid filter codes prior to executing targeted attorney queries.

### Use cases

- Populate dropdown menus and filter controls in custom attorney search interfaces.
- Map user-selected practice areas or languages to corresponding numeric codes before submitting search requests.
- Validate geographic county and state codes against acceptable State Bar search values.
- Synchronize internal lookup tables with the official State Bar classification categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apps-calbar-ca/list-search-options" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "counties": [
    {
      "code": "**",
      "label": "Statewide"
    }
  ],
  "districts": [
    {
      "code": "1",
      "label": "District 1"
    }
  ],
  "languages": [
    {
      "code": "6",
      "label": "African languages"
    }
  ],
  "legal_specialties": [
    {
      "code": "10",
      "label": "Admiralty and Maritime Law"
    }
  ],
  "observed_at_ms": 1798473341992,
  "practice_areas": [
    {
      "code": "1",
      "label": "Administrative Law"
    }
  ],
  "source_url": "https://apps.calbar.ca.gov/attorney/LicenseeSearch/QuickSearch",
  "states": [
    {
      "code": "AL",
      "label": "Alabama"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `counties[].code` | Two-character alphanumeric code for a California county or region. |
| `counties[].label` | Display name of the county or regional grouping. |
| `languages[].code` | Numeric string identifier representing a spoken language. |
| `legal_specialties[].code` | Numeric string code representing a certified legal specialty. |
| `practice_areas[].code` | Numeric string code representing a self-reported area of legal practice. |
| `states[].code` | Two-letter postal abbreviation for a US state or jurisdiction. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the search options were collected. |
| `source_url` | URL of the State Bar search page where these options are published. |

### Notes

- The endpoint takes an empty JSON object as input and accepts no query parameters.
- The returned codes directly populate the filter fields for [apps-calbar-ca/search-attorneys](search-attorneys.md).
- All available option sets are returned completely in a single payload without pagination.
- Data comes from State Bar of California Attorney Search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apps-calbar-ca/list-search-options.json`](../../../catalog/models/apps-calbar-ca/list-search-options.json) · Store page: https://www.sandbase.ai/model/apps-calbar-ca/list-search-options
