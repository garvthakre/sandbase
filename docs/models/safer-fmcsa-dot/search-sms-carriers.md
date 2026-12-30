# FMCSA SAFER and SMS carrier registry Search Sms Carriers API: pricing, parameters and code examples

`safer-fmcsa-dot/search-sms-carriers` · data API · FMCSA SAFER and SMS carrier registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fmcsa-safer-and-sms-carrier-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=safer-fmcsa-dot%2Fsearch-sms-carriers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You want a listing with fleet size and safety totals per carrier, or more than SAFER's 500-match cap allows, and want to page through it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=safer-fmcsa-dot%2Fsearch-sms-carriers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=safer-fmcsa-dot%2Fsearch-sms-carriers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "safer-fmcsa-dot/search-sms-carriers", "query": "WERNER ENTERPRISES"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('safer-fmcsa-dot/search-sms-carriers', {'query': 'WERNER ENTERPRISES'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("safer-fmcsa-dot/search-sms-carriers", {
  "query": "WERNER ENTERPRISES"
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
	result, err := c.Run(ctx, "safer-fmcsa-dot/search-sms-carriers", sandbase.Params{
		"query": "WERNER ENTERPRISES",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/safer-fmcsa-dot/search-sms-carriers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Carrier name text (contains match) or a USDOT number.  |
| `continuation` | string |  | Opaque cursor from a previous call's meta.page.next_cursor (`<page>:<total>`); omit for page 1.  |

## Details

This API searches the FMCSA Safety Measurement System (SMS) database for commercial carriers matching a name substring or a USDOT number. It returns matching records containing registration names, geographic locations, fleet power unit counts, and 24-month inspection and crash totals. Results are paginated at up to 50 entries per request.

### Use cases

- Screen freight carriers by evaluating their fleet sizes and recent 24-month crash and inspection counts.
- Resolve a company name or partial name to its official USDOT registration number and legal entity.
- Identify whether candidate motor carriers are registered as new entrants or authorized for hazardous materials.
- Build regional carrier lists by searching carrier names across specific states, counties, or operating jurisdictions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/safer-fmcsa-dot/search-sms-carriers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "WERNER ENTERPRISES"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque cursor from a previous call's meta.page.next_cursor (`<page>:<total>`); omit for page 1. |
| `query` | string | Yes | Carrier name text (contains match) or a USDOT number. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 3,
  "observed_at_ms": 1798437114745,
  "page": 1,
  "page_size": 50,
  "query": "WERNER ENTERPRISES",
  "results": [
    {
      "city": "OMAHA",
      "country": "US",
      "county": "SARPY",
      "dba_name": null,
      "hazmat": false,
      "legal_name": "WERNER ENTERPRISES INC",
      "new_entrant": true,
      "operation": "Interstate Non-HMSP",
      "passenger": false,
      "power_units": 9851,
      "service_center": "MW",
      "sms_url": "https://ai.fmcsa.dot.gov/SMS/Carrier/53467/Overview.aspx",
      "snapshot_url": "https://safer.fmcsa.dot.gov/query.asp?searchtype=ANY&query_type=queryCarrierSnapshot&query_param=USDOT&query_string=53467",
      "state": "NE",
      "total_crashes": 699,
      "total_inspections": 12035,
      "usdot_number": "53467"
    }
  ],
  "source_url": "https://ai.fmcsa.dot.gov/SMS/Search/Index.aspx",
  "total_count": 3
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].usdot_number` | The carrier's unique identification number assigned by the USDOT. |
| `results[].legal_name` | The official registered business name of the motor carrier. |
| `results[].power_units` | The total number of commercial motor vehicles operated by the carrier. |
| `results[].total_inspections` | Total roadside safety inspections recorded for the carrier over the prior 24 months. |
| `results[].total_crashes` | Total reportable crashes involving the carrier over the prior 24 months. |
| `results[].operation` | The operational classification of the carrier, such as Interstate Non-HMSP. |
| `results[].new_entrant` | Boolean flag indicating if the carrier is currently in the FMCSA New Entrant Program. |
| `total_count` | Total number of carrier records matching the query across all available pages. |

### Notes

- The `query` parameter accepts either a carrier name fragment for broad matching or a single numeric USDOT number for exact retrieval.
- To fetch subsequent pages of results beyond page 1, pass the cursor string from the previous response into the `continuation` parameter.
- Queries with no matching carriers return an HTTP 200 status with an empty `results` list and a `total_count` of 0.
- For full BASIC safety metrics or operating authority details, use the returned USDOT numbers with [safer-fmcsa-dot/get-sms-overview](get-sms-overview.md) or [safer-fmcsa-dot/get-carrier-snapshot](get-carrier-snapshot.md).
- Data comes from FMCSA SAFER and SMS carrier registry and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/safer-fmcsa-dot/search-sms-carriers.json`](../../../catalog/models/safer-fmcsa-dot/search-sms-carriers.json) · Store page: https://www.sandbase.ai/model/safer-fmcsa-dot/search-sms-carriers
