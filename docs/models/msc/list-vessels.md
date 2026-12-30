# MSC shipment tracking and schedules List Vessels API: pricing, parameters and code examples

`msc/list-vessels` · data API · MSC shipment tracking and schedules · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/msc-shipment-tracking-and-schedules.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=msc%2Flist-vessels#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the IMO number for vessel_schedule from a vessel name, or check that a vessel is in MSC's schedule system.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=msc%2Flist-vessels#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=msc%2Flist-vessels#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "msc/list-vessels"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('msc/list-vessels', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("msc/list-vessels", {});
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
	result, err := c.Run(ctx, "msc/list-vessels", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/msc/list-vessels` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Case-insensitive substring matched against the vessel name and IMO number.  |

## Details

This API returns MSC's reference directory of vessels active in its schedule system, providing the vessel name and IMO number for each entry. It accepts an optional case-insensitive search string to filter vessels by name or IMO. When called with an empty payload, it returns the complete list of available vessels.

### Use cases

- Look up a vessel's IMO number by name to use as an input for the [msc/vessel-schedule](vessel-schedule.md) API.
- Verify whether a specific vessel is currently indexed in MSC's scheduling and tracking systems.
- Populate vessel selection dropdowns or autocomplete fields in maritime logistics applications.
- Cross-reference carrier vessel names against standard IMO identifiers for fleet data reconciliation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/msc/list-vessels" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Case-insensitive substring matched against the vessel name and IMO number. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1483,
  "observed_at_ms": 1798441282352,
  "query": null,
  "source_url": "https://www.msc.com/en/search-a-schedule",
  "total_vessels": 1483,
  "vessels": [
    {
      "imo": "9354662",
      "name": "A. IDEFIX"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of vessel objects returned in the response array. |
| `observed_at_ms` | Timestamp in Unix epoch milliseconds when the data was extracted from the source. |
| `query` | The search string submitted with the request, or null if no filter was provided. |
| `source_url` | The MSC schedule search URL where the vessel catalog was retrieved. |
| `total_vessels` | The total count of unique vessels currently registered in MSC's schedule system. |
| `vessels[]` | List of vessel objects matching the search criteria or representing the full directory. |
| `vessels[].imo` | The seven-digit International Maritime Organization (IMO) identification number of the vessel as a string. |
| `vessels[].name` | The official operational name of the vessel. |

### Notes

- The `query` parameter performs a case-insensitive substring match against both `name` and `imo`.
- Duplicate vessel rows provided by MSC's interface are collapsed into single entries in this response.
- Retrieved IMO numbers can be passed directly to [msc/vessel-schedule](vessel-schedule.md) to retrieve port call timelines.
- Data comes from MSC shipment tracking and schedules and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/msc/list-vessels.json`](../../../catalog/models/msc/list-vessels.json) · Store page: https://www.sandbase.ai/model/msc/list-vessels
