# U.S. State Department Travel Advisories Advisory API: pricing, parameters and code examples

`travel-state/advisory` · data API · U.S. State Department Travel Advisories · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-s-state-department-travel-advisories.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=travel-state%2Fadvisory#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up the level and advice for one destination when you know its State Department code (GM, UK, MX) or have its travel.state.gov advisory link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=travel-state%2Fadvisory#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=travel-state%2Fadvisory#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "travel-state/advisory", "code": "AE"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('travel-state/advisory', {'code': 'AE'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("travel-state/advisory", {
  "code": "AE"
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
	result, err := c.Run(ctx, "travel-state/advisory", sandbase.Params{
		"code": "AE",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/travel-state/advisory` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted travel.state.gov advisory page URL instead of `code`, e.g. https://travel.state.gov/content/tsg_aem/us/en/home/international-travel/travel-advisories/destination.deu.html.  |
| `code` | string |  | The State Department's two-character destination code as cadataapi.state.gov uses it, mostly FIPS 10-4 (GM Germany, UK United Kingdom, CH China, KN North Korea), not ISO 3166. Case-insensitive. Pattern: ^[A-Za-z0-9]{2}$.  |

## Details

This API returns the current U.S. Department of State travel advisory details for a single destination, including advisory levels, update dates, and risk summaries. It requires either a two-character State Department destination code or a full travel.state.gov advisory page URL.

### Use cases

- Display current government safety warning levels during flight or hotel checkout flows.
- Alert corporate travel risk management platforms when an employee is routed through a destination with elevated risk.
- Fetch detailed advisory text from a stored travel.state.gov destination URL.
- Populate travel insurance quoting tools with destination safety classifications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/travel-state/advisory" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "AE"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | No | The State Department's two-character destination code as cadataapi.state.gov uses it, mostly FIPS 10-4 (GM Germany, UK United Kingdom, CH China, KN North Korea), not ISO 3166. Case-insensitive. Pattern: ^[A-Za-z0-9]{2}$. |
| `url` | string | No | A pasted travel.state.gov advisory page URL instead of `code`, e.g. https://travel.state.gov/content/tsg_aem/us/en/home/international-travel/travel-advisories/destination.deu.html. |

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
  "code": "AE",
  "source_url": "https://cadataapi.state.gov/api/TravelAdvisories/AE"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | The requested two-character destination code. |
| `source_url` | The upstream State Department endpoint URL for the destination. |
| `advisories` | A list of one or more advisory records filed under the queried code or URL. |
| `advisories[].country` | The destination country or territory name. |
| `advisories[].destination_code` | A three-letter destination identifier used in the advisory URL. |
| `advisories[].level` | An integer representing the advisory threat level, where higher numbers indicate higher risk. |
| `advisories[].level_label` | The text label corresponding to the numeric advisory level, such as 'Reconsider Travel'. |
| `advisories[].published` | The ISO 8601 timestamp with timezone offset indicating when the advisory was originally issued. |
| `advisories[].summary` | The plain-text summary of the advisory, including specific threats and employee restrictions. |
| `advisories[].url` | The canonical travel.state.gov web page URL for this destination's advisory. |

### Notes

- Destination codes are case-insensitive two-character FIPS 10-4 codes (such as GM for Germany or UK for the United Kingdom), not ISO 3166 codes.
- A single destination code may return multiple entries in the `advisories` array if multiple distinct advisories share the code (for example, IS covers both Israel and the West Bank and Gaza).
- Invalid destination codes or URLs that do not match an active advisory return a not_found error.
- To search for destinations by name instead of a known code, use [travel-state/advisories](advisories.md).
- Data comes from U.S. State Department Travel Advisories and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/travel-state/advisory.json`](../../../catalog/models/travel-state/advisory.json) · Store page: https://www.sandbase.ai/model/travel-state/advisory
