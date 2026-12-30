# Legistar Meetings API: pricing, parameters and code examples

`legistar/meetings` · data API · Legistar · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/legistar.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=legistar%2Fmeetings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Council, committee, planning and land-use board and commission meetings for a city: by date window, body id or body name substring, or modified_since to poll for newly posted or updated agendas and minutes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=legistar%2Fmeetings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=legistar%2Fmeetings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "legistar/meetings", "client": "seattle"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('legistar/meetings', {'client': 'seattle'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("legistar/meetings", {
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
	result, err := c.Run(ctx, "legistar/meetings", sandbase.Params{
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

Same call via the path form: `POST /v1/api/legistar/meetings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to` | string |  | Latest meeting date, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `body` | string |  | Substring of the meeting body name (City Council, Planning, Land Use).  |
| `from` | string |  | Earliest meeting date, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `page` | number |  | 1-based page; has_more says whether the next page exists.  |
| `sort` | string |  | Ordering. Defaults to modified_desc with modified_since, otherwise date_desc; date_asc with from lists upcoming meetings first.  |
| `client` | string | yes | Legistar client slug: the subdomain of the city's or county's legistar.com portal (seattle for seattle.legistar.com). Open clients verified 2026-10-27 include seattle, denver, pittsburgh, baltimore, oakland, milwaukee,…  |
| `body_id` | number |  | Only meetings of this body (BodyId from bodies).  |
| `page_size` | number |  | Records per page, 1 to 100.  |
| `modified_since` | string |  | Only meetings created or changed at or after this instant (EventLastModifiedUtc), which moves when an agenda or minutes is posted or revised: YYYY-MM-DD (midnight UTC) or RFC 3339. Defaults the order to modified_desc.…  |

## Details

This API retrieves municipal meeting records for city councils, committees, and commissions hosted on Legistar. It requires a municipality client slug and supports optional filters for date ranges, body identifiers, text matching on body names, or modification timestamps. Results provide meeting metadata including scheduling, location, agenda and minutes statuses, PDF document links, and event IDs.

### Use cases

- Poll for newly published or revised meeting agendas using the modified_since filter.
- Display upcoming city council or planning board meetings within a specified date window.
- Track document statuses such as draft, final, or cancelled meeting minutes.
- Retrieve event_id values to query itemized meeting agendas in downstream requests.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/legistar/meetings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"client": "seattle"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `body` | string | No | Substring of the meeting body name (City Council, Planning, Land Use). |
| `body_id` | number | No | Only meetings of this body (BodyId from bodies). |
| `client` | string | Yes | Legistar client slug: the subdomain of the city's or county's legistar.com portal (seattle for seattle.legistar.com). Open clients verified 2026-10-27 include seattle, denver, pittsburgh, baltimore, oakland, milwaukee, mecklenburg, sanjose, cabq, boston, metro, nashville, columbus, kingcounty, louisville, stpaul, pima, phoenix, alexandria, sonoma-county and madison. nyc and phila need a Legistar token (upstream_blocked); an unknown slug is not_found. Pattern: ^[a-z0-9][a-z0-9-]{1,39}$. |
| `from` | string | No | Earliest meeting date, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `modified_since` | string | No | Only meetings created or changed at or after this instant (EventLastModifiedUtc), which moves when an agenda or minutes is posted or revised: YYYY-MM-DD (midnight UTC) or RFC 3339. Defaults the order to modified_desc. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}([Tt][0-9]{2}:[0-9]{2}:[0-9]{2}(\.[0-9]{1,7})?([Zz]/[+-][0-9]{2}:[0-9]{2}))?$. |
| `page` | number | No | 1-based page; has_more says whether the next page exists. |
| `page_size` | number | No | Records per page, 1 to 100. |
| `sort` | string | No | Ordering. Defaults to modified_desc with modified_since, otherwise date_desc; date_asc with from lists upcoming meetings first. |
| `to` | string | No | Latest meeting date, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "client": "seattle",
  "count": 20,
  "has_more": true,
  "license": {
    "attribution": "seattle legislative records, published through the Legistar Web API (Granicus)",
    "name": "Public record",
    "url": "https://seattle.legistar.com"
  },
  "observed_at_ms": 1798437253627,
  "operation": "meetings",
  "page": 1,
  "page_size": 20,
  "records": [
    {
      "agenda_file_url": null,
      "agenda_published_utc": null,
      "agenda_status": "Final",
      "api_url": "https://webapi.legistar.com/v1/seattle/events/6968",
      "body_id": 138,
      "body_name": "City Council",
      "comment": null,
      "date": "2027-01-12",
      "event_id": 6968,
      "guid": "BF6F9370-8C12-4BC3-85C7-3ADC258C0025",
      "insite_url": "https://seattle.legistar.com/MeetingDetail.aspx?LEGID=6968&GID=393&G=FFE3B678-CEF6-4197-84AC-5204EA4CFC0C",
      "last_modified_utc": "2026-12-21T15:27:11.24Z",
      "license": {
        "attribution": "seattle legislative records, published through the Legistar Web API (Granicus)",
        "name": "Public record",
        "url": "https://seattle.legistar.com"
      },
      "location": "Council Chamber, City Hall\r\n600 4th Avenue\r\nSeattle, WA 98104",
      "minutes_file_url": null,
      "minutes_published_utc": null,
      "minutes_status": "Draft",
      "source_url": "https://seattle.legistar.com/MeetingDetail.aspx?LEGID=6968&GID=393&G=FFE3B678-CEF6-4197-84AC-5204EA4CFC0C",
      "time": "2:00 PM",
      "video_status": "Public",
      "video_url": null
    }
  ],
  "schema_version": "1.1.0",
  "source_url": "https://webapi.legistar.com/v1/seattle/events?%24orderby=EventDate+desc%2CEventId+desc&%24top=21&%24skip=0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].event_id` | Unique numeric identifier for the meeting event. |
| `records[].body_id` | Numeric identifier of the legislative body holding the meeting. |
| `records[].body_name` | Name of the government body, committee, or board. |
| `records[].date` | Scheduled meeting date in YYYY-MM-DD format. |
| `records[].time` | Scheduled local meeting start time. |
| `records[].location` | Physical room or address description where the meeting occurs. |
| `records[].agenda_status` | Current publication status of the agenda, such as Final, Draft, or Cancelled. |
| `records[].agenda_file_url` | Direct URL to the published agenda PDF document, or null if unavailable. |
| `records[].last_modified_utc` | Timestamp in ISO 8601 UTC format indicating when the event record was last updated. |
| `has_more` | Boolean indicating whether additional pages of results are available. |

### Notes

- Date parameters `from` and `to` require YYYY-MM-DD format, while `modified_since` accepts YYYY-MM-DD or full RFC 3339 timestamps.
- Pagination uses 1-based indexing via `page` alongside `page_size` (1 to 100), with `has_more` signaling additional records.
- You can use the `body_id` values from [legistar/bodies](bodies.md) to filter events, and pass `records[].event_id` into [legistar/meeting-agenda](meeting-agenda.md) to retrieve agenda line items.
- Data comes from Legistar and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/legistar/meetings.json`](../../../catalog/models/legistar/meetings.json) · Store page: https://www.sandbase.ai/model/legistar/meetings
