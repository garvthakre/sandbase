# Legistar Bodies API: pricing, parameters and code examples

`legistar/bodies` · data API · Legistar · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/legistar.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=legistar%2Fbodies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The bodies a city tracks in Legistar: council, committees, planning and zoning boards, commissions and departments, with type, active flag, member count and contact.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=legistar%2Fbodies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=legistar%2Fbodies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "legistar/bodies", "client": "seattle"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('legistar/bodies', {'client': 'seattle'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("legistar/bodies", {
  "client": "seattle"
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
	result, err := c.Run(ctx, "legistar/bodies", sandbase.Params{
		"client": "seattle",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/legistar/bodies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; has_more says whether the next page exists.  |
| `type` | string |  | Substring of the body type name (City Council, Council Committee, Department, Board).  |
| `query` | string |  | Substring of the body name (Planning, Land Use, Zoning, Committee).  |
| `client` | string | yes | Legistar client slug: the subdomain of the city's or county's legistar.com portal (seattle for seattle.legistar.com). Open clients verified 2026-10-27 include seattle, denver, pittsburgh, baltimore, oakland, milwaukee,…  |
| `page_size` | number |  | Records per page, 1 to 100.  |
| `active_only` | boolean |  | Only bodies flagged active.  |

## Details

This API retrieves municipal and county bodies tracked in Legistar, including city councils, committees, commissions, and departments. It requires a Legistar client slug and allows optional filtering by active status, body name, or body type. The returned body identifiers can be used across other legislative endpoints.

### Use cases

- Find the numeric identifier for a specific city council or committee to query its upcoming meetings.
- List all active municipal boards and commissions for a target jurisdiction.
- Filter local government bodies by type substring, such as departments or council committees.
- Look up public contact links and member counts for local legislative committees.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/legistar/bodies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"client": "seattle"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `active_only` | boolean | No | Only bodies flagged active. |
| `client` | string | Yes | Legistar client slug: the subdomain of the city's or county's legistar.com portal (seattle for seattle.legistar.com). Open clients verified 2026-10-27 include seattle, denver, pittsburgh, baltimore, oakland, milwaukee, mecklenburg, sanjose, cabq, boston, metro, nashville, columbus, kingcounty, louisville, stpaul, pima, phoenix, alexandria, sonoma-county and madison. nyc and phila need a Legistar token (upstream_blocked); an unknown slug is not_found. Pattern: ^[a-z0-9][a-z0-9-]{1,39}$. |
| `page` | number | No | 1-based page; has_more says whether the next page exists. |
| `page_size` | number | No | Records per page, 1 to 100. |
| `query` | string | No | Substring of the body name (Planning, Land Use, Zoning, Committee). |
| `type` | string | No | Substring of the body type name (City Council, Council Committee, Department, Board). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "client": "seattle",
  "count": 19,
  "has_more": false,
  "license": {
    "attribution": "seattle legislative records, published through the Legistar Web API (Granicus)",
    "name": "Public record",
    "url": "https://seattle.legistar.com"
  },
  "observed_at_ms": 1798437253018,
  "operation": "bodies",
  "page": 1,
  "page_size": 20,
  "records": [
    {
      "active": true,
      "api_url": "https://webapi.legistar.com/v1/seattle/bodies/138",
      "body_id": 138,
      "contact_email": null,
      "contact_name": null,
      "contact_phone": null,
      "description": "http://www.seattle.gov/council",
      "guid": "A88A4B29-1569-4262-AAB4-5E928687DEBF",
      "last_modified_utc": "2014-05-27T22:02:38.02Z",
      "license": {
        "attribution": "seattle legislative records, published through the Legistar Web API (Granicus)",
        "name": "Public record",
        "url": "https://seattle.legistar.com"
      },
      "meets": true,
      "name": "City Council",
      "number_of_members": 9,
      "source_url": "https://seattle.legistar.com/DepartmentDetail.aspx?ID=138",
      "type": "City Council",
      "type_id": 42
    }
  ],
  "schema_version": "1.1.0",
  "source_url": "https://webapi.legistar.com/v1/seattle/bodies?%24filter=BodyActiveFlag+eq+1&%24orderby=BodyName+asc%2CBodyId+asc&%24top=21&%24skip=0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].body_id` | Unique integer identifier for the body in Legistar. |
| `records[].name` | Full display name of the body, such as a committee or council name. |
| `records[].type` | Category or classification of the body, such as City Council or Council Committee. |
| `records[].type_id` | Integer identifier for the body classification type. |
| `records[].active` | Boolean flag indicating whether the body is currently active. |
| `records[].number_of_members` | Total count of official members seated on the body. |
| `records[].meets` | Boolean flag indicating whether the body holds formal meetings. |
| `records[].source_url` | Web URL to the body's public detail page on the jurisdiction's Legistar portal. |
| `records[].last_modified_utc` | Timestamp of the last record update in ISO 8601 UTC format. |
| `has_more` | Boolean indicating whether additional records exist beyond the current page. |

### Notes

- The `client` parameter must match the jurisdiction's Legistar subdomain (for example, `seattle` for seattle.legistar.com).
- Pagination is controlled using 1-based `page` and `page_size` (1 to 100), with `has_more` indicating additional pages.
- Pass the resulting `body_id` into [legistar/meetings](meetings.md) or [legistar/legislation-search](legislation-search.md) to filter events and bills by committee.
- Data comes from Legistar and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/legistar/bodies.json`](../../../catalog/models/legistar/bodies.json) · Store page: https://www.sandbase.ai/model/legistar/bodies
