# Publicpurchase.com List Agency Open Bids API: pricing, parameters and code examples

`publicpurchase/list-agency-open-bids` · data API · Publicpurchase.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/publicpurchase-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=publicpurchase%2Flist-agency-open-bids#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the currently open solicitations of one agency found through `list_agencies`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=publicpurchase%2Flist-agency-open-bids#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=publicpurchase%2Flist-agency-open-bids#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "publicpurchase/list-agency-open-bids", "agency_id": "bellevue,wa"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('publicpurchase/list-agency-open-bids', {'agency_id': 'bellevue,wa'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("publicpurchase/list-agency-open-bids", {
  "agency_id": "bellevue,wa"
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
	result, err := c.Run(ctx, "publicpurchase/list-agency-open-bids", sandbase.Params{
		"agency_id": "bellevue,wa",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/publicpurchase/list-agency-open-bids` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively, a pasted agency page URL such as https://www.publicpurchase.com/gems/bellevue,wa/buyer/public/home; the agency id is read from the path.  |
| `agency_id` | string |  | Native agency id as the site's path segment, e.g. `bellevue,wa` or `uintahco,ut` (from `list_agencies`). `syndicated:...` ids are accepted by the schema but rejected as invalid input: those agencies have no widget.…  |

## Details

Returns all currently open public solicitations posted by a specific agency on PublicPurchase. The request requires either a native agency identifier (such as `bellevue,wa`) or a direct agency page URL. It provides bid identifiers, titles, descriptions, closing dates, and direct links to bid details.

### Use cases

- Track active requests for proposals (RFPs) and bids published by a specific city or local agency.
- Monitor impending deadlines and time remaining for open municipal contracts.
- Audit public procurement opportunities for a target agency discovered via the agency directory.
- Collect solicitation details and direct portal links for automated vendor notification pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/publicpurchase/list-agency-open-bids" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"agency_id": "bellevue,wa"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency_id` | string | No | Native agency id as the site's path segment, e.g. `bellevue,wa` or `uintahco,ut` (from `list_agencies`). `syndicated:...` ids are accepted by the schema but rejected as invalid input: those agencies have no widget. Pattern: ^([A-Za-z0-9][A-Za-z0-9_.-]*/syndicated:[0-9]+),[A-Za-z]{2}$. |
| `url` | string | No | Alternatively, a pasted agency page URL such as https://www.publicpurchase.com/gems/bellevue,wa/buyer/public/home; the agency id is read from the path. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency_id": "bellevue,wa",
  "agency_name": "City of Bellevue (WA)",
  "bids": [
    {
      "addenda": [],
      "bid_id": "218562",
      "description": "The City is seeking a software solution that provides end-to-end management of the public disclosure process that the City is required to abide by per RCW 42...",
      "detail_login_required": true,
      "detail_url": "https://www.publicpurchase.com/gems/bellevue,wa/bid/bidView?bidId=218562",
      "end_date": "2027-02-02T14:00:00-08:00",
      "end_date_text": "Feb 02, 2027 2:00:00 PM PST",
      "start_date": "2026-12-22T10:00:01-08:00",
      "start_date_text": "Dec 22, 2026 10:00:01 AM PST",
      "time_left_text": "36 days 5 hours",
      "time_zone_abbr": "PST",
      "title": "RFP #26106 - Public Records Request Management Software"
    }
  ],
  "count": 1,
  "observed_at_ms": 1798476666236,
  "region": "WA",
  "source_url": "https://www.publicpurchase.com/gems/bellevue,wa/buyer/public/publicInfo"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agency_id` | The unique native identifier of the agency formatted as a name and region code. |
| `agency_name` | The display name of the public agency, typically including the state code. |
| `count` | The total number of open bids returned for this agency. |
| `bids[].bid_id` | The unique numeric identifier for the specific bid solicitation. |
| `bids[].title` | The official solicitation number and title of the bid. |
| `bids[].description` | A short summary or excerpt describing the scope of the solicitation. |
| `bids[].end_date` | The submission deadline expressed as an ISO 8601 string including the agency's local time zone offset. |
| `bids[].time_left_text` | Human-readable countdown duration remaining until the bid closing time. |
| `bids[].detail_url` | Direct URL to the solicitation view page on PublicPurchase, which requires a supplier login to access. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the data was retrieved. |

### Notes

- Input `agency_id` values can be retrieved using [publicpurchase/list-agencies](list-agencies.md); syndicated IDs starting with `syndicated:` lack public widgets and will result in an error.
- All open bids are returned in a single array; the endpoint does not support pagination, filtering, or closed solicitation history.
- Agencies that have not enabled the public procurement widget will return a valid response containing an empty `bids` array.
- Data comes from Publicpurchase.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/publicpurchase/list-agency-open-bids.json`](../../../catalog/models/publicpurchase/list-agency-open-bids.json) · Store page: https://www.sandbase.ai/model/publicpurchase/list-agency-open-bids
