# Legistar Meeting Agenda API: pricing, parameters and code examples

`legistar/meeting-agenda` · data API · Legistar · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/legistar.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=legistar%2Fmeeting-agenda#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Agenda items of one meeting by its numeric Legistar EventId (event_id from meetings, or the LEGID= parameter of a MeetingDetail.aspx URL): every item with title, linked legislative file and its page, action taken,…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=legistar%2Fmeeting-agenda#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=legistar%2Fmeeting-agenda#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "legistar/meeting-agenda", "client": "seattle", "event_id": 6968}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('legistar/meeting-agenda', {'client': 'seattle', 'event_id': 6968})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("legistar/meeting-agenda", {
  "client": "seattle",
  "event_id": 6968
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
	result, err := c.Run(ctx, "legistar/meeting-agenda", sandbase.Params{
		"client": "seattle",
		"event_id": 6968,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/legistar/meeting-agenda` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Case-insensitive keyword; only items whose title, file, type, action or notes contain it are returned. total_items still counts every item.  |
| `client` | string | yes | Legistar client slug: the subdomain of the city's or county's legistar.com portal (seattle for seattle.legistar.com). Open clients verified 2026-10-27 include seattle, denver, pittsburgh, baltimore, oakland, milwaukee,…  |
| `event_id` | number | yes | Legistar EventId of the meeting.  |
| `include_notes` | boolean |  | Fetch agenda and minutes notes (converted from RTF to plain text).  |
| `include_votes` | boolean |  | Fetch each member's vote for items with a recorded result, one request per item, at most 20 items per call (the rest keep votes null and the result is marked partial). Combine with query.  |
| `include_attachments` | boolean |  | Fetch attachment links for each linked file.  |

## Details

This API retrieves the full list of agenda items and metadata for a specific local government meeting using its Legistar Event ID. It returns item details such as agenda sequences, titles, linked legislative files, actions taken, and voting outcomes. Requests require a municipal client slug and a numeric event ID.

### Use cases

- Displaying the ordered agenda schedule and discussion topics for an upcoming city council session.
- Tracking final legislative votes, movers, and seconders for items heard during a specific meeting.
- Filtering meeting records for specific keywords like zoning amendments or property addresses.
- Accessing converted plain-text agenda and minutes notes alongside formal committee actions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/legistar/meeting-agenda" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"client": "seattle", "event_id": 6968}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `client` | string | Yes | Legistar client slug: the subdomain of the city's or county's legistar.com portal (seattle for seattle.legistar.com). Open clients verified 2026-10-27 include seattle, denver, pittsburgh, baltimore, oakland, milwaukee, mecklenburg, sanjose, cabq, boston, metro, nashville, columbus, kingcounty, louisville, stpaul, pima, phoenix, alexandria, sonoma-county and madison. nyc and phila need a Legistar token (upstream_blocked); an unknown slug is not_found. Pattern: ^[a-z0-9][a-z0-9-]{1,39}$. |
| `event_id` | number | Yes | Legistar EventId of the meeting. |
| `include_attachments` | boolean | No | Fetch attachment links for each linked file. |
| `include_notes` | boolean | No | Fetch agenda and minutes notes (converted from RTF to plain text). |
| `include_votes` | boolean | No | Fetch each member's vote for items with a recorded result, one request per item, at most 20 items per call (the rest keep votes null and the result is marked partial). Combine with query. |
| `query` | string | No | Case-insensitive keyword; only items whose title, file, type, action or notes contain it are returned. total_items still counts every item. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "client": "seattle",
  "count": 34,
  "event_id": 6968,
  "items": [
    {
      "action": null,
      "action_text": null,
      "agenda_note": "Members of the public may register for remote or in-person Public Comment to address the Council. Speakers must be registered in order to be recognized by th...",
      "agenda_number": null,
      "agenda_sequence": 1,
      "attachments": [],
      "consent": false,
      "event_id": 6968,
      "event_item_id": 127912,
      "last_modified_utc": "2026-12-21T15:40:00.927Z",
      "license": {
        "attribution": "seattle legislative records, published through the Legistar Web API (Granicus)",
        "name": "Public record",
        "url": "https://seattle.legistar.com"
      },
      "matter_file": null,
      "matter_id": null,
      "matter_name": null,
      "matter_status": null,
      "matter_type": null,
      "matter_url": null,
      "minutes_note": null,
      "minutes_sequence": 1,
      "mover": null,
      "passed": null,
      "passed_label": null,
      "roll_call": false,
      "seconder": null,
      "tally": null,
      "title": null,
      "votes": null
    }
  ],
  "license": {
    "attribution": "seattle legislative records, published through the Legistar Web API (Granicus)",
    "name": "Public record",
    "url": "https://seattle.legistar.com"
  },
  "meeting": {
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
  },
  "observed_at_ms": 1798442316917,
  "operation": "meeting_agenda",
  "query": null,
  "schema_version": "1.1.0",
  "source_url": "https://seattle.legistar.com/MeetingDetail.aspx?LEGID=6968&GID=393&G=FFE3B678-CEF6-4197-84AC-5204EA4CFC0C",
  "total_items": 34
}
```

### Response fields

| Field | Meaning |
|---|---|
| `event_id` | The unique numeric identifier of the meeting event within the Legistar system. |
| `total_items` | Total count of agenda items recorded for this meeting, regardless of any active search query filter. |
| `meeting.body_name` | The name of the governing body or committee holding the meeting, such as City Council. |
| `meeting.date` | The scheduled date of the meeting formatted as YYYY-MM-DD. |
| `meeting.location` | Physical address or chamber room location where the meeting is held. |
| `items[].event_item_id` | Unique numeric identifier for the individual agenda item entry. |
| `items[].agenda_sequence` | The numeric sort order of the item as it appears on the official agenda. |
| `items[].title` | The header or descriptive title of the agenda item. |
| `items[].agenda_note` | Plain text notes or public instructions associated with the agenda entry. |
| `items[].votes` | Array of individual member votes recorded for the item, or null if unrecorded or not requested. |

### Notes

- To obtain the numeric `event_id`, query meetings using [legistar/meetings](meetings.md) or read the `LEGID=` parameter from a meeting's Legistar URL.
- Filtering by `query` performs a case-insensitive search across item titles, files, types, actions, and notes while leaving `total_items` unchanged.
- Setting `include_votes` to true fetches individual voter roll calls for up to 20 items per request; additional items retain null vote values.
- Linked legislative matters can be analyzed further by passing their identifiers to [legistar/legislation-detail](legislation-detail.md).
- Data comes from Legistar and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/legistar/meeting-agenda.json`](../../../catalog/models/legistar/meeting-agenda.json) · Store page: https://www.sandbase.ai/model/legistar/meeting-agenda
