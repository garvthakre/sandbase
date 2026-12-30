# Legistar Legislation Detail API: pricing, parameters and code examples

`legistar/legislation-detail` · data API · Legistar · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/legistar.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=legistar%2Flegislation-detail#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

One legislative file by its numeric Legistar MatterId (matter_id from legislation_search, or the ID= parameter of a LegislationDetail.aspx URL): the matter summary plus, by default, its sponsors, action history (each…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=legistar%2Flegislation-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=legistar%2Flegislation-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "legistar/legislation-detail", "client": "seattle", "matter_id": 17797}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('legistar/legislation-detail', {'client': 'seattle', 'matter_id': 17797})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("legistar/legislation-detail", {
  "client": "seattle",
  "matter_id": 17797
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
	result, err := c.Run(ctx, "legistar/legislation-detail", sandbase.Params{
		"client": "seattle",
		"matter_id": 17797,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/legistar/legislation-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `client` | string | yes | Legistar client slug: the subdomain of the city's or county's legistar.com portal (seattle for seattle.legistar.com). Open clients verified 2026-10-27 include seattle, denver, pittsburgh, baltimore, oakland, milwaukee,…  |
| `include` | array |  | Sections to fetch (one extra request each). Defaults to all three; sections not requested are null.  |
| `matter_id` | number | yes | Legistar MatterId.  |

## Details

This API retrieves full details for a single legislative file from a municipality's Legistar portal using its numeric matter ID. It requires the client subdomain and the matter ID, returning the record's summary attributes along with optional sections for sponsors, legislative action history, and attached files.

### Use cases

- Track the progress and outcome of a specific municipal ordinance through committee votes and floor actions.
- Download attached staff reports, fiscal notes, and presentation slides associated with a council resolution.
- Display detailed bill metadata and official sponsor lists within a civic dashboard.
- Deep-link users directly to official public portal pages using the generated source URL and unique matter GUID.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/legistar/legislation-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"client": "seattle", "matter_id": 17797}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `client` | string | Yes | Legistar client slug: the subdomain of the city's or county's legistar.com portal (seattle for seattle.legistar.com). Open clients verified 2026-10-27 include seattle, denver, pittsburgh, baltimore, oakland, milwaukee, mecklenburg, sanjose, cabq, boston, metro, nashville, columbus, kingcounty, louisville, stpaul, pima, phoenix, alexandria, sonoma-county and madison. nyc and phila need a Legistar token (upstream_blocked); an unknown slug is not_found. Pattern: ^[a-z0-9][a-z0-9-]{1,39}$. |
| `include` | array<string> | No | Sections to fetch (one extra request each). Defaults to all three; sections not requested are null. |
| `matter_id` | number | Yes | Legistar MatterId. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "client": "seattle",
  "included": [
    "sponsors"
  ],
  "license": {
    "attribution": "seattle legislative records, published through the Legistar Web API (Granicus)",
    "name": "Public record",
    "url": "https://seattle.legistar.com"
  },
  "observed_at_ms": 1798442315737,
  "operation": "legislation_detail",
  "record": {
    "agenda_date": "2026-12-15",
    "api_url": "https://webapi.legistar.com/v1/seattle/matters/17797",
    "attachments": [
      {
        "attachment_id": 50372,
        "file_name": "439f307d-77f1-47fc-9679-88205fd8b838.pdf",
        "is_hyperlink": false,
        "is_supporting_document": false,
        "last_modified_utc": "2026-12-14T18:38:15.297Z",
        "matter_version": "0",
        "name": "Minutes",
        "url": "https://legistar2.granicus.com/seattle/attachments/439f307d-77f1-47fc-9679-88205fd8b838.pdf"
      }
    ],
    "body_id": 169,
    "body_name": "City Clerk",
    "enactment_date": null,
    "enactment_number": null,
    "file_number": "Min 590",
    "guid": "B8920F05-CD0F-4D5E-A7DB-DE14AD080143",
    "history": [
      {
        "action": "adopted",
        "action_date": "2026-12-15T14:00:00",
        "action_text": "The Minutes were adopted on the Consent Calendar by the following vote, and the President signed the Minutes (Min):",
        "agenda_note": null,
        "body_id": 138,
        "body_name": "City Council",
        "event_id": 6960,
        "history_id": 127808,
        "matter_version": "1",
        "minutes_note": null,
        "mover": null,
        "passed": true,
        "passed_label": "Pass",
        "seconder": null,
        "tally": null
      }
    ],
    "intro_date": "2026-12-14",
    "last_modified_utc": "2026-12-17T17:44:03.987Z",
    "license": {
      "attribution": "seattle legislative records, published through the Legistar Web API (Granicus)",
      "name": "Public record",
      "url": "https://seattle.legistar.com"
    },
    "matter_id": 17797,
    "name": null,
    "notes": null,
    "passed_date": "2026-12-15",
    "requester": null,
    "source_url": "https://seattle.legistar.com/LegislationDetail.aspx?ID=17797&GUID=B8920F05-CD0F-4D5E-A7DB-DE14AD080143",
    "sponsors": [],
    "status": "Adopted",
    "status_id": 95,
    "title": "December 8, 2026",
    "type": "Minutes (Min)",
    "type_id": 66,
    "version": "1"
  },
  "schema_version": "1.1.0",
  "source_url": "https://webapi.legistar.com/v1/seattle/matters/17797"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `record.matter_id` | The numeric unique identifier for the legislative file in Legistar. |
| `record.file_number` | The official municipal legislative file or bill number, such as 'Min 590'. |
| `record.title` | The title or subject summary of the legislative item. |
| `record.status` | The current disposition of the item, such as 'Adopted' or 'In Committee'. |
| `record.body_name` | The municipal body currently assigned or acting on the legislation. |
| `record.history[].action` | The specific legislative step or vote taken, such as 'adopted' or 'referred'. |
| `record.history[].passed` | Boolean indicator of whether the recorded legislative action or vote passed. |
| `record.attachments[].url` | Direct HTTPS URL to the attached file, typically pointing to a hosted PDF. |
| `record.source_url` | Direct link to view the file on the municipality's public Legistar web portal. |

### Notes

- You can find candidate `matter_id` values by querying the [legistar/legislation-search](legislation-search.md) endpoint or from the `ID=` parameter in Legistar URLs.
- By default, the response includes `sponsors`, `history`, and `attachments`; supply specific keys in the `include` array to limit which nested sections are fetched.
- The `client` parameter must match the municipal subdomain (e.g., 'seattle' for seattle.legistar.com); unknown clients return a 404 error, while restricted portals like 'nyc' return an upstream blocked status.
- Data comes from Legistar and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/legistar/legislation-detail.json`](../../../catalog/models/legistar/legislation-detail.json) · Store page: https://www.sandbase.ai/model/legistar/legislation-detail
