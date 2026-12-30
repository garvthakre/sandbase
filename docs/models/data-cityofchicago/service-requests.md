# Chicago Data Portal Service Requests API: pricing, parameters and code examples

`data-cityofchicago/service-requests` · data API · Chicago Data Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/chicago-data-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cityofchicago%2Fservice-requests#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Questions about Chicago 311 requests (potholes, graffiti, street lights, rodents, ...) by type, status, ward, area or time window, or one request by its SR number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cityofchicago%2Fservice-requests#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cityofchicago%2Fservice-requests#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cityofchicago/service-requests"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cityofchicago/service-requests', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cityofchicago/service-requests", {});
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
	result, err := c.Run(ctx, "data-cityofchicago/service-requests", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cityofchicago/service-requests` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ward` | number |  | Ward.  |
| `limit` | number |  | Limit.  |
| `order` | string |  | Order.  |
| `where` | string |  | Extra SoQL predicate ANDed with the typed filters, for example `duplicate = false` or `within_circle(location,41.8781,-87.6298,500)`.  |
| `cursor` | string |  | Row offset: the `next_cursor` of the previous page, sent with the same filters. Pattern: ^[0-9]{1,12}$.  |
| `status` | string |  | Status.  |
| `sr_type` | string |  | Exact request type as published (see `rows` with `select: sr_type,count(*) as n`, `group: sr_type` for the list), for example `Pothole in Street Complaint`, `Graffiti Removal Request`, `Street Light Out Complaint`.  |
| `zip_code` | string |  | Pattern: ^[0-9]{5}$.  |
| `sr_number` | string |  | Exact service request number, for example `SR26-01969475`. When given, no match is not_found. Pattern: ^[A-Za-z0-9-]+$.  |
| `created_after` | string |  | Requests created at or after this Chicago local time (`created_date >=`). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}:[0-9]{2})?$.  |
| `community_area` | number |  | Community area.  |
| `created_before` | string |  | Requests created before this Chicago local time (`created_date <`). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}:[0-9]{2})?$.  |
| `modified_after` | string |  | Requests modified at or after this Chicago local time (`last_modified_date >=`), the change-timestamp filter for incremental pulls. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}:[0-9]{2})?$.  |
| `owner_department` | string |  | Exact owning department, for example `Streets and Sanitation`, `CDOT - Department of Transportation`, `Aviation`.  |

## Details

This API retrieves Chicago 311 service request records with details on incident types, handling departments, resolution statuses, and geographic locations. It accepts optional typed filters such as service request number, category, status, ward, community area, ZIP code, or local timestamp bounds. Requests can also include custom SoQL predicates and pagination parameters.

### Use cases

- Look up the current status and history of an incident using its exact service request number.
- Track open infrastructure complaints, such as potholes or broken street lights, within a specific ward or ZIP code.
- Execute recurring incremental data syncs by querying requests modified after a given timestamp.
- Find local service requests within a geographic radius using coordinate filters in the custom where parameter.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cityofchicago/service-requests" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `community_area` | number | No | Community area. |
| `created_after` | string | No | Requests created at or after this Chicago local time (`created_date >=`). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}:[0-9]{2})?$. |
| `created_before` | string | No | Requests created before this Chicago local time (`created_date <`). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}:[0-9]{2})?$. |
| `cursor` | string | No | Row offset: the `next_cursor` of the previous page, sent with the same filters. Pattern: ^[0-9]{1,12}$. |
| `limit` | number | No | Limit. |
| `modified_after` | string | No | Requests modified at or after this Chicago local time (`last_modified_date >=`), the change-timestamp filter for incremental pulls. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}:[0-9]{2})?$. |
| `order` | string | No | Order. |
| `owner_department` | string | No | Exact owning department, for example `Streets and Sanitation`, `CDOT - Department of Transportation`, `Aviation`. |
| `sr_number` | string | No | Exact service request number, for example `SR26-01969475`. When given, no match is not_found. Pattern: ^[A-Za-z0-9-]+$. |
| `sr_type` | string | No | Exact request type as published (see `rows` with `select: sr_type,count(*) as n`, `group: sr_type` for the list), for example `Pothole in Street Complaint`, `Graffiti Removal Request`, `Street Light Out Complaint`. |
| `status` | string | No | Status. |
| `ward` | number | No | Ward. |
| `where` | string | No | Extra SoQL predicate ANDed with the typed filters, for example `duplicate = false` or `within_circle(location,41.8781,-87.6298,500)`. |
| `zip_code` | string | No | Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "data_last_modified": "Mon, 28 Dec 2026 15:22:24 GMT",
  "dataset_id": "v6vf-nfxy",
  "dataset_url": "https://data.cityofchicago.org/d/v6vf-nfxy",
  "limit": 25,
  "next_cursor": "25",
  "observed_at_ms": 1798473437293,
  "offset": 0,
  "requests": [
    {
      "city": "Chicago",
      "closed_date": "2026-12-28T09:14:55.000",
      "community_area": null,
      "created_date": "2026-12-28T09:14:54.000",
      "created_department": null,
      "duplicate": false,
      "last_modified_date": "2026-12-28T09:14:55.000",
      "latitude": null,
      "legacy_record": false,
      "legacy_sr_number": null,
      "longitude": null,
      "origin": "Internet",
      "owner_department": "Aviation",
      "parent_sr_number": null,
      "police_district": null,
      "source_url": "https://data.cityofchicago.org/resource/v6vf-nfxy.json?sr_number=SR26-02535790",
      "sr_number": "SR26-02535790",
      "sr_short_code": "AVN",
      "sr_type": "Aircraft Noise Complaint",
      "state": "Illinois",
      "status": "Completed",
      "street_address": "10510 W ZEMKE RD",
      "ward": null,
      "zip_code": "60666"
    }
  ],
  "source_url": "https://data.cityofchicago.org/resource/v6vf-nfxy.json?%24select=sr_number%2Csr_type%2Csr_short_code%2Cowner_department%2Ccreated_department%2Cstatus%2Corigi..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `requests[].sr_number` | Unique service request identifier string, formatted such as SR26-02535790. |
| `requests[].sr_type` | Official category of the service request, such as Aircraft Noise Complaint or Pothole in Street Complaint. |
| `requests[].status` | Current processing state of the request, such as Open or Completed. |
| `requests[].owner_department` | Municipal department responsible for investigating or addressing the request. |
| `requests[].created_date` | Timestamp when the service request was created, in Chicago local time formatted as ISO 8601. |
| `requests[].street_address` | Street address associated with the reported issue. |
| `requests[].latitude` | North-south geographic coordinate in decimal degrees, or null if coordinates are unavailable. |
| `next_cursor` | Row offset string to provide in the cursor parameter of the next request to fetch the next page. |

### Notes

- Date filters (created_after, created_before, modified_after) require Chicago local time formatted as YYYY-MM-DD or YYYY-MM-DDTHH:MM:SS.
- Paginate using limit (1 to 1000, defaults to 25) and pass the returned next_cursor value into the cursor parameter on subsequent requests.
- Queries with valid filters that match no records return an empty requests array, whereas querying a nonexistent sr_number returns a not_found error.
- For dataset aggregates, grouping, or arbitrary column selections, use [data-cityofchicago/rows](rows.md).
- Data comes from Chicago Data Portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cityofchicago/service-requests.json`](../../../catalog/models/data-cityofchicago/service-requests.json) · Store page: https://www.sandbase.ai/model/data-cityofchicago/service-requests
