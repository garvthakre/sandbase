# Find a Tender (UK) List Notices API: pricing, parameters and code examples

`find-tender-service-gov-uk/list-notices` · data API · Find a Tender (UK) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/find-a-tender-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=find-tender-service-gov-uk%2Flist-notices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Bulk or incremental monitoring of UK above-threshold procurement notices.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=find-tender-service-gov-uk%2Flist-notices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=find-tender-service-gov-uk%2Flist-notices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "find-tender-service-gov-uk/list-notices"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('find-tender-service-gov-uk/list-notices', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("find-tender-service-gov-uk/list-notices", {});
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
	result, err := c.Run(ctx, "find-tender-service-gov-uk/list-notices", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/find-tender-service-gov-uk/list-notices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Releases per page (a page of 100 is about 1 MB).  |
| `stage` | string |  | Restrict to one stage.  |
| `cursor` | string |  | The `next_cursor` of a previous call. Pass it alone: it already carries the window, stage and limit.  |
| `updated_to` | string |  | Only releases updated before this instant; same format. The server pins it to 'now' when omitted so a cursor walk is stable. Pattern: ^\d{4}-\d{2}-\d{2}(T\d{2}:\d{2}:\d{2})?$.  |
| `updated_from` | string |  | Only releases updated at or after this instant, `YYYY-MM-DD` or `YYYY-MM-DDTHH:MM:SS` (UK time). Pattern: ^\d{4}-\d{2}-\d{2}(T\d{2}:\d{2}:\d{2})?$.  |

## Details

Returns summary rows of UK above-threshold procurement notices published on Find a Tender, sorted with the newest updates first. It accepts filters for update time windows and procurement stage, or a cursor string for traversing pages. Keyword queries are not supported on this endpoint.

### Use cases

- Ingesting newly published UK procurement notices on a recurring schedule.
- Monitoring contract award notices and identifying winning suppliers.
- Filtering recent public tender updates by procurement stage.
- Backfilling historical UK procurement notice packages across specific time windows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/find-tender-service-gov-uk/list-notices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | The `next_cursor` of a previous call. Pass it alone: it already carries the window, stage and limit. |
| `limit` | number | No | Releases per page (a page of 100 is about 1 MB). |
| `stage` | string | No | Restrict to one stage. |
| `updated_from` | string | No | Only releases updated at or after this instant, `YYYY-MM-DD` or `YYYY-MM-DDTHH:MM:SS` (UK time). Pattern: ^\d{4}-\d{2}-\d{2}(T\d{2}:\d{2}:\d{2})?$. |
| `updated_to` | string | No | Only releases updated before this instant; same format. The server pins it to 'now' when omitted so a cursor walk is stable. Pattern: ^\d{4}-\d{2}-\d{2}(T\d{2}:\d{2}:\d{2})?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "country": "GB",
  "language": "en",
  "next_cursor": "https://www.find-tender.service.gov.uk/api/1.0/ocdsReleasePackages?limit=100&updatedTo=2026-12-28T05:50:25&cursor=dXBkYXRlZFRvPTIwMjYtMTItMjhUMDU6NTA6MjV8bmV...",
  "notices": [
    {
      "api_url": "https://www.find-tender.service.gov.uk/api/1.0/ocdsReleasePackages/122421-2026",
      "buyer": {
        "id": "GB-PPON-PHTN-1551-GCQH",
        "name": "British Council"
      },
      "classification": null,
      "date": "2026-12-28T03:49:15Z",
      "lots_count": null,
      "main_procurement_category": null,
      "notice_id": "122421-2026",
      "notice_url": "https://www.find-tender.service.gov.uk/Notice/122421-2026",
      "ocid": "ocds-h6vhtk-07d3af",
      "procurement_method": null,
      "procurement_url": "https://www.find-tender.service.gov.uk/procurement/ocds-h6vhtk-07d3af",
      "status": null,
      "suppliers": [],
      "tags": [
        "contractAmendment"
      ],
      "tender_period_end": null,
      "title": "Printing goodies items and event management for Practitioner's workshop and ELT networking event.",
      "value": null
    }
  ],
  "observed_at_ms": 1798437025933,
  "package": {
    "license": "http://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/",
    "ocds_version": "1.1",
    "published_date": "2026-12-28T03:49:15Z",
    "publisher": "Cabinet Office",
    "uri": "https://www.find-tender.service.gov.uk/api/1.0/ocdsReleasePackages?limit=100&updatedTo=2026-12-28T05:50:25"
  },
  "source_url": "https://www.find-tender.service.gov.uk/api/1.0/ocdsReleasePackages?limit=100"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of notice records returned in the current response page. |
| `next_cursor` | The full URL or token string used to retrieve the next page of results. |
| `notices[].notice_id` | The unique identifier assigned to the notice publication, formatted as an index and year. |
| `notices[].ocid` | The Open Contracting Data Standard identifier for the overall procurement process. |
| `notices[].date` | The publication timestamp of the notice in ISO 8601 UTC format. |
| `notices[].buyer.name` | The legal name of the contracting authority issuing the notice. |
| `notices[].suppliers[].id` | The organization registry identifier for an awarded supplier, such as a Companies House number. |
| `notices[].tags[]` | The OCDS release tags indicating the stage and type of the update, such as 'award' or 'contractAmendment'. |
| `package.published_date` | The timestamp indicating when the release package was compiled by the publisher. |

### Notes

- To paginate, pass the value from `next_cursor` as the `cursor` parameter on subsequent requests; it retains the time window, limit, and stage filters.
- Timestamp parameters `updated_from` and `updated_to` require UK time in either `YYYY-MM-DD` or `YYYY-MM-DDTHH:MM:SS` format.
- This endpoint does not support free-text keyword search; use [find-tender-service-gov-uk/search-opportunities](search-opportunities.md) to query opportunities by keyword.
- Data comes from Find a Tender (UK) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/find-tender-service-gov-uk/list-notices.json`](../../../catalog/models/find-tender-service-gov-uk/list-notices.json) · Store page: https://www.sandbase.ai/model/find-tender-service-gov-uk/list-notices
