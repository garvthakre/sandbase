# Legistar Legislation Search API: pricing, parameters and code examples

`legistar/legislation-search` · data API · Legistar · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/legistar.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=legistar%2Flegislation-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search a city's legislative files (ordinances, resolutions, council bills, rezonings, appointments) in its Legistar system by title keyword (an address, a street, rezone, zoning), type, status, sponsoring body, passed…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=legistar%2Flegislation-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=legistar%2Flegislation-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "legistar/legislation-search", "client": "seattle"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('legistar/legislation-search', {'client': 'seattle'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("legistar/legislation-search", {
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
	result, err := c.Run(ctx, "legistar/legislation-search", sandbase.Params{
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

Same call via the path form: `POST /v1/api/legistar/legislation-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; has_more says whether the next page exists.  |
| `sort` | string |  | Ordering. Defaults to modified_desc with modified_since, passed_desc with a passed window, otherwise introduced_desc.  |
| `type` | string |  | Substring of the matter type name (Ordinance, Resolution, Council Bill, Bill, Appointment). Type names differ per client.  |
| `query` | string |  | Case-insensitive substring of the matter title: an address or street (406 South Quitman), rezone, zoning, short-term rental.  |
| `client` | string | yes | Legistar client slug: the subdomain of the city's or county's legistar.com portal (seattle for seattle.legistar.com). Open clients verified 2026-10-27 include seattle, denver, pittsburgh, baltimore, oakland, milwaukee,…  |
| `status` | string |  | Substring of the status name (Passed, Adopted, Failed, In Committee).  |
| `body_id` | number |  | Only matters whose current body has this BodyId (see bodies).  |
| `page_size` | number |  | Records per page, 1 to 100.  |
| `passed_since` | string |  | Only matters passed on or after this date (MatterPassedDate). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `passed_until` | string |  | Only matters passed on or before this date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `modified_since` | string |  | Only matters created or changed at or after this instant (MatterLastModifiedUtc): YYYY-MM-DD (midnight UTC) or RFC 3339 such as 2026-10-20T08:30:00Z or 2026-10-20T01:30:00-07:00. Pass the newest last_modified_utc you…  |
| `introduced_since` | string |  | Only matters introduced on or after this date (MatterIntroDate). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `introduced_until` | string |  | Only matters introduced on or before this date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API searches municipal legislative files, including ordinances, resolutions, council bills, and rezonings, across city and county Legistar systems. It requires a municipal client slug and supports filtering by title keywords, status, matter type, committee body ID, and date ranges. Results are returned as paginated summaries containing matter IDs, file numbers, titles, statuses, and public portal URLs.

### Use cases

- Track rezoning proposals and development ordinances matching specific street names or neighborhood keywords.
- Poll for newly introduced or updated legislation using the modified timestamp filter.
- Filter all ordinances and resolutions passed by city council within a specific fiscal year or date window.
- Retrieve matters assigned to a specific municipal committee to monitor its active pipeline.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/legistar/legislation-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"client": "seattle"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `body_id` | number | No | Only matters whose current body has this BodyId (see bodies). |
| `client` | string | Yes | Legistar client slug: the subdomain of the city's or county's legistar.com portal (seattle for seattle.legistar.com). Open clients verified 2026-10-27 include seattle, denver, pittsburgh, baltimore, oakland, milwaukee, mecklenburg, sanjose, cabq, boston, metro, nashville, columbus, kingcounty, louisville, stpaul, pima, phoenix, alexandria, sonoma-county and madison. nyc and phila need a Legistar token (upstream_blocked); an unknown slug is not_found. Pattern: ^[a-z0-9][a-z0-9-]{1,39}$. |
| `introduced_since` | string | No | Only matters introduced on or after this date (MatterIntroDate). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `introduced_until` | string | No | Only matters introduced on or before this date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `modified_since` | string | No | Only matters created or changed at or after this instant (MatterLastModifiedUtc): YYYY-MM-DD (midnight UTC) or RFC 3339 such as 2026-10-20T08:30:00Z or 2026-10-20T01:30:00-07:00. Pass the newest last_modified_utc you have seen to poll for changes; defaults the order to modified_desc. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}([Tt][0-9]{2}:[0-9]{2}:[0-9]{2}(\.[0-9]{1,7})?([Zz]/[+-][0-9]{2}:[0-9]{2}))?$. |
| `page` | number | No | 1-based page; has_more says whether the next page exists. |
| `page_size` | number | No | Records per page, 1 to 100. |
| `passed_since` | string | No | Only matters passed on or after this date (MatterPassedDate). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `passed_until` | string | No | Only matters passed on or before this date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `query` | string | No | Case-insensitive substring of the matter title: an address or street (406 South Quitman), rezone, zoning, short-term rental. |
| `sort` | string | No | Ordering. Defaults to modified_desc with modified_since, passed_desc with a passed window, otherwise introduced_desc. |
| `status` | string | No | Substring of the status name (Passed, Adopted, Failed, In Committee). |
| `type` | string | No | Substring of the matter type name (Ordinance, Resolution, Council Bill, Bill, Appointment). Type names differ per client. |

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
  "observed_at_ms": 1798437250657,
  "operation": "legislation_search",
  "page": 1,
  "page_size": 20,
  "records": [
    {
      "agenda_date": "2026-12-15",
      "api_url": "https://webapi.legistar.com/v1/seattle/matters/17797",
      "body_id": 169,
      "body_name": "City Clerk",
      "enactment_date": null,
      "enactment_number": null,
      "file_number": "Min 590",
      "guid": "B8920F05-CD0F-4D5E-A7DB-DE14AD080143",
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
      "status": "Adopted",
      "status_id": 95,
      "title": "December 8, 2026",
      "type": "Minutes (Min)",
      "type_id": 66,
      "version": "1"
    }
  ],
  "schema_version": "1.1.0",
  "source_url": "https://webapi.legistar.com/v1/seattle/matters?%24orderby=MatterIntroDate+desc%2CMatterId+desc&%24top=21&%24skip=0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_more` | Boolean flag indicating whether more pages of results exist. |
| `records[].matter_id` | Unique integer identifier for the legislative item, used as input for detailed matter queries. |
| `records[].file_number` | Official public legislative file number or tracking code assigned to the matter. |
| `records[].title` | Title or descriptive summary of the legislative matter. |
| `records[].type` | Classification of the matter, such as Ordinance, Resolution, or Minutes. |
| `records[].status` | Current legislative status of the item, such as Adopted or Heard in Committee. |
| `records[].body_name` | Name of the government body or committee currently associated with the matter. |
| `records[].intro_date` | Date the matter was introduced, formatted as YYYY-MM-DD, or null if not recorded. |
| `records[].last_modified_utc` | ISO 8601 UTC timestamp indicating when the matter was last created or modified. |
| `records[].source_url` | Direct URL to the public LegislationDetail web page on the municipality's Legistar portal. |

### Notes

- The client parameter takes the Legistar portal subdomain (for example, 'seattle' for seattle.legistar.com).
- Pagination is 1-based using page and page_size, which accepts between 1 and 100 records per request.
- Date filter parameters require YYYY-MM-DD format, whereas modified_since accepts either YYYY-MM-DD or full RFC 3339 timestamps.
- You can find valid body_id values using [legistar/bodies](bodies.md) and look up detailed history for a record's matter_id using [legistar/legislation-detail](legislation-detail.md).
- Data comes from Legistar and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/legistar/legislation-search.json`](../../../catalog/models/legistar/legislation-search.json) · Store page: https://www.sandbase.ai/model/legistar/legislation-search
