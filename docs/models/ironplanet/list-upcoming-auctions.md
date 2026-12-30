# IronPlanet List Upcoming Auctions API: pricing, parameters and code examples

`ironplanet/list-upcoming-auctions` · data API · IronPlanet · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ironplanet.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ironplanet%2Flist-upcoming-auctions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the sale group ids of upcoming online auctions before listing their lots.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ironplanet%2Flist-upcoming-auctions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ironplanet%2Flist-upcoming-auctions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ironplanet/list-upcoming-auctions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ironplanet/list-upcoming-auctions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ironplanet/list-upcoming-auctions", {});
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
	result, err := c.Run(ctx, "ironplanet/list-upcoming-auctions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ironplanet/list-upcoming-auctions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `realm_id` | number |  | Site realm: 1 IronPlanet (default), 21 TruckPlanet, 22 GovPlanet, 3 Europe, 2 Australia, 23 GovPlanet EU, 71 SalvageSale.  |

## Details

Returns a list of scheduled auction events for a specified marketplace realm, including sale group identifiers, event names, and timing details. It requires an optional realm identifier to target specific regions or specialized divisions such as GovPlanet or TruckPlanet.

### Use cases

- Discover upcoming auction dates and times across specific marketplace realms.
- Obtain sale group identifiers needed to query detailed catalog items in lot-listing endpoints.
- Monitor scheduled auction activity across international divisions like Europe and Australia.
- Differentiate between single-day and multi-day online sales.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ironplanet/list-upcoming-auctions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `realm_id` | number | No | Site realm: 1 IronPlanet (default), 21 TruckPlanet, 22 GovPlanet, 3 Europe, 2 Australia, 23 GovPlanet EU, 71 SalvageSale. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auctions": [
    {
      "auction_type": "online",
      "end": "2026-12-28T15:00-08:00",
      "lots_url": "https://www.ironplanet.com/jsp/s/auction.ips?msg=117340",
      "multi_day": false,
      "name": "28-Dec-26 FE",
      "realm_id": 1,
      "sale_event_id": 131238,
      "sale_group_id": 117340,
      "start": "2026-12-28T07:00-08:00",
      "status": "ACTIVE"
    }
  ],
  "observed_at_ms": 1798474465574,
  "realm_id": 1,
  "source_url": "https://www.ironplanet.com/api/auctions/upcoming/1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `auctions[].sale_group_id` | Unique numeric identifier for the auction sale group, used to retrieve associated inventory lots. |
| `auctions[].sale_event_id` | Internal numeric identifier for the specific auction event. |
| `auctions[].name` | Descriptive title or display name of the auction event. |
| `auctions[].start` | Scheduled start time formatted as an ISO 8601 string with UTC offset. |
| `auctions[].end` | Scheduled closing time formatted as an ISO 8601 string with UTC offset. |
| `auctions[].status` | Current event status, such as ACTIVE. |
| `auctions[].lots_url` | Web URL pointing to the browser-accessible lot listings for the auction. |
| `auctions[].multi_day` | Boolean flag indicating whether the auction spans more than one day. |
| `realm_id` | Numeric identifier of the marketplace realm queried. |

### Notes

- The `realm_id` defaults to `1` (IronPlanet) if not provided in the request.
- Passing an invalid realm ID or one with no scheduled events returns an empty `auctions` array.
- Use the returned `sale_group_id` as the input to [ironplanet/list-auction-lots](list-auction-lots.md) to retrieve equipment listed in the auction.
- Data comes from IronPlanet and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ironplanet/list-upcoming-auctions.json`](../../../catalog/models/ironplanet/list-upcoming-auctions.json) · Store page: https://www.sandbase.ai/model/ironplanet/list-upcoming-auctions
