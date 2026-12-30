# U.S. State Department Travel Advisories Country Information API: pricing, parameters and code examples

`travel-state/country-information` · data API · U.S. State Department Travel Advisories · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-s-state-department-travel-advisories.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=travel-state%2Fcountry-information#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Passport, visa and vaccination requirements, emergency numbers, local-law warnings or U.S.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=travel-state%2Fcountry-information#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=travel-state%2Fcountry-information#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "travel-state/country-information", "code": "KN"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('travel-state/country-information', {'code': 'KN'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("travel-state/country-information", {
  "code": "KN"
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
	result, err := c.Run(ctx, "travel-state/country-information", sandbase.Params{
		"code": "KN",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/travel-state/country-information` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string | yes | The State Department's two-character FIPS 10-4 destination code, e.g. GM Germany, UK United Kingdom, MX Mexico. Case-insensitive. Pattern: ^[A-Za-z0-9]{2}$.  |

## Details

This API returns the U.S. State Department's country information details for a specific destination, broken down into plain-text sections covering legal, medical, and consular guidance. It requires a two-character FIPS 10-4 destination code as an input parameter.

### Use cases

- Displaying entry, exit, and visa requirements to users planning international travel.
- Providing emergency contact details and street addresses for local U.S. embassies and consulates.
- Warning travelers about local laws, arrest procedures, and destination-specific legal risks.
- Informing travelers of local healthcare conditions, medical facility readiness, and transportation safety.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/travel-state/country-information" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "KN"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | The State Department's two-character FIPS 10-4 destination code, e.g. GM Germany, UK United Kingdom, MX Mexico. Case-insensitive. Pattern: ^[A-Za-z0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "area": "KoreaDemocraticPeoplesRepublicof",
  "code": "KN",
  "destination_description": "Learn about the U.S. relationship to countries around the world.",
  "embassies_and_consulates": "Embassy Name: Embassy of Sweden Pyongyang\nStreet Address: Munsu-Dong District,\nDemocratic People's Republic of Korea\nPhone: +46 8 405 10 00 (main switchboard...",
  "entry_exit_requirements": "U.S. passports are not valid for travel into, in, or through the Democratic People’s Republic of Korea (DPRK, North Korea) due to the serious and mounting ri...",
  "health": "If you have medical problems, do not travel to North Korea:\n- Medical facilities in the DPRK lack resources and electricity.\n- Medical personnel have inadequ...",
  "last_updated": "2025-08-11",
  "local_laws_and_special_circumstances": "LOCAL LAWS\nArrest Notification: If you are arrested or detained, ask police or prison officials to notify the Embassy of Sweden immediately. See our webpage ...",
  "safety_and_security": "Please see the sections on “Local Laws and Special Circumstances” and “Criminal Penalties.”\nCrime: North Korea does not release crime statistics. Petty theft...",
  "source_url": "https://cadataapi.state.gov/api/CountryTravelInformation/KN",
  "travel_and_transportation": "TRAFFIC SAFETY AND ROAD CONDITIONS: Road conditions and driving habits in a foreign country can differ significantly from those in the United States. The inf..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `area` | The internal name or label of the destination area or country. |
| `code` | The two-character FIPS 10-4 destination code submitted in the request. |
| `destination_description` | A brief overview of the destination and the U.S. relationship with it. |
| `embassies_and_consulates` | Plain-text contact details, names, addresses, and telephone numbers for relevant embassies and consulates. |
| `entry_exit_requirements` | Plain-text details regarding passport validity, visa rules, and border entry or exit restrictions. |
| `health` | Health advisories, medical facility conditions, and health-related warnings for travelers in the area. |
| `last_updated` | The date the State Department last updated the country information page, formatted as YYYY-MM-DD. |
| `local_laws_and_special_circumstances` | Legal notices, arrest notification protocols, and specific local customs or penalties. |
| `safety_and_security` | Information on crime, security threats, and general safety conditions in the country. |
| `travel_and_transportation` | Details on local road conditions, driving rules, and public transit safety. |

### Notes

- Destination codes must be two-character FIPS 10-4 codes (matching ^[A-Za-z0-9]{2}$), which are case-insensitive.
- FIPS 10-4 codes used by this endpoint can differ from those used in advisory feeds (for example, Burma is 'BM' here, but 'MM' in advisories).
- This endpoint returns detailed informational sections; for standard travel advisory risk levels, use [travel-state/advisory](advisory.md) or [travel-state/advisories](advisories.md).
- Data comes from U.S. State Department Travel Advisories and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/travel-state/country-information.json`](../../../catalog/models/travel-state/country-information.json) · Store page: https://www.sandbase.ai/model/travel-state/country-information
