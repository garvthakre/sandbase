# Legistar Officials API: pricing, parameters and code examples

`legistar/officials` · data API · Legistar · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/legistar.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=legistar%2Fofficials#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who holds office in a city's bodies: council members, committee and commission members and department heads from Legistar office records, with name, title, member type, email when published, body and term dates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=legistar%2Fofficials#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=legistar%2Fofficials#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "legistar/officials", "client": "seattle"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('legistar/officials', {'client': 'seattle'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("legistar/officials", {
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
	result, err := c.Run(ctx, "legistar/officials", sandbase.Params{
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

Same call via the path form: `POST /v1/api/legistar/officials` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `body` | string |  | Substring of the body name (City Council, Planning Commission).  |
| `page` | number |  | 1-based page; has_more says whether the next page exists.  |
| `query` | string |  | Substring of the person's full name.  |
| `client` | string | yes | Legistar client slug: the subdomain of the city's or county's legistar.com portal (seattle for seattle.legistar.com). Open clients verified 2026-10-27 include seattle, denver, pittsburgh, baltimore, oakland, milwaukee,…  |
| `body_id` | number |  | Only office records of this body (BodyId from bodies).  |
| `active_on` | string |  | Date the office must be held on. Defaults to today (UTC). Ignored when active_only is false. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `page_size` | number |  | Records per page, 1 to 100.  |
| `active_only` | boolean |  | false returns historical office records too.  |

## Details

This API returns municipal officeholders, including council members, commissioners, and department heads, sourced from city Legistar portals. Requests require a client identifier representing the jurisdiction's portal subdomain, and by default return records active as of the query date. Users can filter by body identifier, body name substring, person name, or historical term dates.

### Use cases

- Identify current members and leadership of a specific municipal committee or council.
- Look up published government email addresses and profile links for elected officials.
- Retrieve historical term start and end dates for past council members.
- Match a city official's Legistar person ID across legislative records and voting histories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/legistar/officials" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"client": "seattle"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `active_on` | string | No | Date the office must be held on. Defaults to today (UTC). Ignored when active_only is false. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `active_only` | boolean | No | false returns historical office records too. |
| `body` | string | No | Substring of the body name (City Council, Planning Commission). |
| `body_id` | number | No | Only office records of this body (BodyId from bodies). |
| `client` | string | Yes | Legistar client slug: the subdomain of the city's or county's legistar.com portal (seattle for seattle.legistar.com). Open clients verified 2026-10-27 include seattle, denver, pittsburgh, baltimore, oakland, milwaukee, mecklenburg, sanjose, cabq, boston, metro, nashville, columbus, kingcounty, louisville, stpaul, pima, phoenix, alexandria, sonoma-county and madison. nyc and phila need a Legistar token (upstream_blocked); an unknown slug is not_found. Pattern: ^[a-z0-9][a-z0-9-]{1,39}$. |
| `page` | number | No | 1-based page; has_more says whether the next page exists. |
| `page_size` | number | No | Records per page, 1 to 100. |
| `query` | string | No | Substring of the person's full name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active_on": "2026-12-28",
  "client": "seattle",
  "count": 20,
  "has_more": true,
  "license": {
    "attribution": "seattle legislative records, published through the Legistar Web API (Granicus)",
    "name": "Public record",
    "url": "https://seattle.legistar.com"
  },
  "observed_at_ms": 1798437255701,
  "operation": "officials",
  "page": 1,
  "page_size": 20,
  "records": [
    {
      "api_url": "https://webapi.legistar.com/v1/seattle/officerecords/772",
      "body_id": 169,
      "body_name": "City Clerk",
      "email": null,
      "end_date": "2030-01-08",
      "first_name": null,
      "full_name": "No Sponsor Required",
      "last_modified_utc": "2015-02-13T17:12:48.033Z",
      "last_name": "No Sponsor Required",
      "license": {
        "attribution": "seattle legislative records, published through the Legistar Web API (Granicus)",
        "name": "Public record",
        "url": "https://seattle.legistar.com"
      },
      "member_type": "Member",
      "office_record_id": 772,
      "person_id": 488,
      "sort": 435,
      "source_url": "https://seattle.legistar.com/PersonDetail.aspx?ID=488",
      "start_date": "2015-02-13",
      "title": null
    }
  ],
  "schema_version": "1.1.0",
  "source_url": "https://webapi.legistar.com/v1/seattle/officerecords?%24filter=OfficeRecordStartDate+le+datetime%272026-12-28T23%3A59%3A59%27+and+OfficeRecordEndDate+ge+date..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `active_on` | The reference date used to evaluate active office records, formatted as YYYY-MM-DD. |
| `has_more` | Boolean indicator of whether another page of results exists beyond the current page. |
| `records[].office_record_id` | Unique integer identifier for the specific office term record. |
| `records[].person_id` | Unique integer identifier for the individual holding the office. |
| `records[].full_name` | Full name of the official or placeholder entity. |
| `records[].body_id` | Unique integer identifier for the government body or department. |
| `records[].body_name` | Name of the government body, such as City Council or City Clerk. |
| `records[].member_type` | Role category held within the body, such as Member or Chair. |
| `records[].start_date` | Term start date formatted as YYYY-MM-DD. |
| `records[].end_date` | Term end date formatted as YYYY-MM-DD. |

### Notes

- The `client` parameter must be the subdomain of the city's Legistar portal (such as `seattle` for seattle.legistar.com).
- Results are active on the current date by default; set `active_only` to `false` to include expired historical terms, or provide `active_on` as YYYY-MM-DD to check a past date.
- Pagination uses 1-based `page` numbers with `page_size` between 1 and 100, and `has_more` indicates if additional records exist.
- Use body identifiers obtained from [legistar/bodies](bodies.md) in the `body_id` parameter to scope results to a single agency or committee.
- Data comes from Legistar and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/legistar/officials.json`](../../../catalog/models/legistar/officials.json) · Store page: https://www.sandbase.ai/model/legistar/officials
