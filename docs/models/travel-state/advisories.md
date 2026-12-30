# U.S. State Department Travel Advisories API: pricing, parameters and code examples

`travel-state/advisories` · data API · U.S. State Department Travel Advisories · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-s-state-department-travel-advisories.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=travel-state%2Fadvisories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which destinations are Level 4 Do Not Travel, or what the U.S.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=travel-state%2Fadvisories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=travel-state%2Fadvisories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "travel-state/advisories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('travel-state/advisories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("travel-state/advisories", {});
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
	result, err := c.Run(ctx, "travel-state/advisories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/travel-state/advisories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `level` | number |  | Keep only advisories at this level: 1 exercise normal precautions, 2 exercise increased caution, 3 reconsider travel, 4 do not travel.  |
| `query` | string |  | Keep only destinations whose name contains this text (case-insensitive), e.g. `korea` or `guinea`.  |

## Details

This API returns all current U.S. Department of State travel advisories, detailing advisory levels, risk summaries, and page links. It accepts optional parameters to filter results by advisory level and destination name substring.

### Use cases

- Identify all global destinations currently classified as Level 4 (Do Not Travel).
- Look up the current advisory level and risk summary for a country by name.
- Monitor global travel advisory updates and risk changes over time.
- Show official safety guidance to users booking international travel.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/travel-state/advisories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `level` | number | No | Keep only advisories at this level: 1 exercise normal precautions, 2 exercise increased caution, 3 reconsider travel, 4 do not travel. |
| `query` | string | No | Keep only destinations whose name contains this text (case-insensitive), e.g. `korea` or `guinea`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "advisories": [
    {
      "code": "AE",
      "country": "United Arab Emirates",
      "destination_code": "are",
      "level": 3,
      "level_label": "Reconsider Travel",
      "published": "2026-12-20T19:00:00-05:00",
      "summary": "Reconsider travel to the United Arab Emirates due to terrorism and armed conflict.\nU.S. government employee travel restrictions\nDue to safety risks, U.S. gov...",
      "title": "United Arab Emirates - Level 3: Reconsider Travel",
      "updated": "2026-12-20T19:00:00-05:00",
      "url": "https://travel.state.gov/content/tsg_aem/us/en/home/international-travel/travel-advisories/destination.are.html"
    }
  ],
  "published_total": 218,
  "source_url": "https://cadataapi.state.gov/api/TravelAdvisories"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `advisories[].country` | Name of the destination country or territory. |
| `advisories[].destination_code` | Three-letter code identifying current destination pages, which is null on legacy pages. |
| `advisories[].level` | Numerical advisory tier from 1 (exercise normal precautions) to 4 (do not travel). |
| `advisories[].level_label` | Standardized description of the advisory level, such as 'Reconsider Travel'. |
| `advisories[].summary` | Plain-text summary explaining the specific threats and safety conditions. |
| `advisories[].published` | ISO 8601 date-time string with UTC offset indicating when the advisory was first published. |
| `advisories[].updated` | ISO 8601 date-time string with UTC offset indicating when the advisory was last updated. |
| `advisories[].url` | Full URL to the official travel advisory web page. |
| `published_total` | Total count of published advisories available. |

### Notes

- Filters that match no destinations return an empty `advisories` array.
- The dataset includes older legacy entries; retain items with a non-null `destination_code` to work strictly with current pages.
- To fetch a single advisory by code or URL, use [travel-state/advisory](advisory.md).
- For entry requirements, local laws, health information, and embassy details, use [travel-state/country-information](country-information.md).
- Data comes from U.S. State Department Travel Advisories and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/travel-state/advisories.json`](../../../catalog/models/travel-state/advisories.json) · Store page: https://www.sandbase.ai/model/travel-state/advisories
