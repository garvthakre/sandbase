# Colorado Secretary of State Entity API: pricing, parameters and code examples

`sos-state-co-us/entity` · data API · Colorado Secretary of State · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/colorado-secretary-of-state.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sos-state-co-us%2Fentity#inspect)

**Price:** variable (reference: $0.006) · **Modes:** sync

You have an entity_id from `search` (or a Colorado SOS ID number) and need the current record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.006)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sos-state-co-us%2Fentity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sos-state-co-us%2Fentity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sos-state-co-us/entity", "entity_id": "20201707433"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sos-state-co-us/entity', {'entity_id': '20201707433'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sos-state-co-us/entity", {
  "entity_id": "20201707433"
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
	result, err := c.Run(ctx, "sos-state-co-us/entity", sandbase.Params{
		"entity_id": "20201707433",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sos-state-co-us/entity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `entity_id` | string | yes | 11-digit Colorado SOS ID number of a business entity (e.g. 20201707433 for Palantir Technologies Inc.). Trade name and trademark IDs (record_kind other than entity in `search`) are not entities and answer not_found.…  |

## Details

This API retrieves detailed public record information for a single Colorado business entity using its 11-digit Secretary of State identification number. Returned data includes the entity's legal name, registration status, entity type, formation date, jurisdiction, and official addresses for its principal office and registered agent. Colorado does not publish officer or director details in this record.

### Use cases

- Verify whether a Colorado-registered business is currently in good standing.
- Retrieve the registered agent name and service address for legal notifications.
- Confirm the formation date and original jurisdiction of a foreign corporation.
- Locate direct links to the state's official detail and historical filing pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sos-state-co-us/entity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"entity_id": "20201707433"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `entity_id` | string | Yes | 11-digit Colorado SOS ID number of a business entity (e.g. 20201707433 for Palantir Technologies Inc.). Trade name and trademark IDs (record_kind other than entity in `search`) are not entities and answer not_found. Pattern: ^[0-9]{11}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "additional_details": {},
  "entity_id": "20201707433",
  "filings_url": "https://www.sos.state.co.us/biz/BusinessEntityHistory.do?quitButtonDestination=BusinessEntityDetail&pi1=1&nameTyp=ENT&masterFileId=20201707433&entityId2=2020...",
  "form": "Foreign Corporation",
  "formation_date": "2020-08-18",
  "jurisdiction": "Delaware",
  "name": "Palantir Technologies Inc.",
  "observed_at_ms": 1798473473496,
  "periodic_report_month": "August",
  "principal_office": {
    "mailing_address": "19505 Biscayne Boulevard, Suite 2350, Aventura, FL 33180, US",
    "street_address": "19505 Biscayne Boulevard, Suite 2350, Aventura, FL 33180, US"
  },
  "registered_agent": {
    "mailing_address": "7700 E Arapahoe Rd Ste 220, Centennial, CO 80112, US",
    "name": "C T CORPORATION SYSTEM",
    "street_address": "7700 E Arapahoe Rd Ste 220, Centennial, CO 80112, US"
  },
  "source_url": "https://www.sos.state.co.us/biz/BusinessEntityDetail.do?quitButtonDestination=BusinessEntityResults&nameTyp=ENT&masterFileId=20201707433&entityId2=2020170743...",
  "status": "Good Standing"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `entity_id` | The 11-digit Colorado Secretary of State business entity identification number. |
| `name` | Legal entity name, including any official status suffix such as a dissolution date when present. |
| `status` | Current registration status of the entity, such as 'Good Standing'. |
| `form` | Spelled-out legal entity type, such as 'Foreign Corporation' or 'Limited Liability Company'. |
| `formation_date` | Registration date in Colorado in YYYY-MM-DD format. |
| `jurisdiction` | The state, territory, or country where the entity was originally organized. |
| `periodic_report_month` | The calendar month during which the entity's annual periodic report must be filed. |
| `principal_office.street_address` | Physical street address of the company's primary office. |
| `registered_agent.name` | Name of the appointed individual or commercial registered agent. |
| `filings_url` | Direct URL to the entity's filing history page on the Colorado Secretary of State website. |

### Notes

- The `entity_id` parameter requires an exact 11-digit numeric string matching the pattern `^[0-9]{11}$`.
- IDs for trade names and trademarks cannot be looked up with this endpoint and will return a `not_found` response.
- You can look up an entity ID by company name using [sos-state-co-us/search](search.md), or retrieve submitted document records via [sos-state-co-us/filings](filings.md).
- Data comes from Colorado Secretary of State and is returned as the source publishes it.

### Pricing

$0.006 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sos-state-co-us/entity.json`](../../../catalog/models/sos-state-co-us/entity.json) · Store page: https://www.sandbase.ai/model/sos-state-co-us/entity
