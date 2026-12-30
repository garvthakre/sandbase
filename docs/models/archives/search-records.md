# National Archives (NARA) Catalog Search Records API: pricing, parameters and code examples

`archives/search-records` · data API · National Archives (NARA) Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-archives-nara-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=archives%2Fsearch-records#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Searching US National Archives historical documents, federal records, photographs, treaties, and digitized archival holdings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=archives%2Fsearch-records#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=archives%2Fsearch-records#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "archives/search-records", "limit": 10, "query": "Constitution of the United States"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('archives/search-records', {'limit': 10, 'query': 'Constitution of the United States'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("archives/search-records", {
  "limit": 10,
  "query": "Constitution of the United States"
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
	result, err := c.Run(ctx, "archives/search-records", sandbase.Params{
		"limit": 10,
		"query": "Constitution of the United States",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/archives/search-records` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number.  |
| `limit` | number |  | Results per page (default 20, max 100).  |
| `query` | string |  | Full-text search query. Terms can be joined with one AND, OR or NOT: whaling AND logbook. When the terms are quoted, put parentheses around them with a space inside each: ( "Valley Forge" AND "George Washington" ).  |
| `end_date` | string |  | Optional end year or YYYY-MM-DD filter.  |
| `start_date` | string |  | Optional start year or YYYY-MM-DD filter.  |
| `record_type` | string |  | Optional record type filter (e.g. description).  |
| `continuation` | string |  | Opaque continuation cursor returned by the previous page.  |
| `available_online` | boolean |  | When true, return only records with digitized online objects.  |
| `level_of_description` | string |  | Optional archival hierarchy level filter.  |

## Details

This API searches the US National Archives and Records Administration (NARA) Catalog and returns matching archival record descriptions. Requests accept full-text queries along with optional filters for online availability, archival hierarchy level, record type, and date ranges.

### Use cases

- Locating digitized historical documents and treaties held across National Archives facilities.
- Filtering federal records by archival hierarchy levels such as items or file units.
- Finding primary source materials and photographic collections by keyword and date range.
- Retrieving National Archives identifier (na_id) numbers to inspect full record details with [archives/get-record](get-record.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/archives/search-records" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 10, "query": "Constitution of the United States"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `available_online` | boolean | No | When true, return only records with digitized online objects. |
| `continuation` | string | No | Opaque continuation cursor returned by the previous page. |
| `end_date` | string | No | Optional end year or YYYY-MM-DD filter. |
| `level_of_description` | string | No | Optional archival hierarchy level filter. |
| `limit` | number | No | Results per page (default 20, max 100). |
| `page` | number | No | 1-based page number. |
| `query` | string | No | Full-text search query. Terms can be joined with one AND, OR or NOT: whaling AND logbook. When the terms are quoted, put parentheses around them with a space inside each: ( "Valley Forge" AND "George Washington" ). |
| `record_type` | string | No | Optional record type filter (e.g. description). |
| `start_date` | string | No | Optional start year or YYYY-MM-DD filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "access_restriction": "Unrestricted",
      "digital_object_count": 9,
      "general_records_types": [
        "Textual Records"
      ],
      "holding_location": "National Archives at Washington, DC - Textual Reference",
      "level_of_description": "item",
      "na_id": "1667751",
      "record_group_number": "11",
      "record_type": "description",
      "scope_and_content": null,
      "title": "Constitution of the United States",
      "url": "https://catalog.archives.gov/id/1667751",
      "use_restriction": "Unrestricted"
    }
  ],
  "page": 1,
  "total": 576658
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].na_id` | Unique National Archives identifier string for the catalog record. |
| `items[].title` | Official title or name assigned to the archival record. |
| `items[].level_of_description` | Archival hierarchy tier for the entry, such as 'item' or 'fileUnit'. |
| `items[].digital_object_count` | Total count of digitized media files attached to this record. |
| `items[].holding_location` | Specific National Archives facility or branch currently storing the physical record. |
| `items[].record_group_number` | Government agency record group identifier assigned to the document collection. |
| `items[].scope_and_content` | Narrative summary describing the subject matter and contents of the record, or null if unprovided. |
| `items[].url` | Direct URL to view the catalog entry on the public National Archives website. |
| `page` | Current 1-based page number of the returned result set. |
| `total` | Total number of records matching the search criteria across all pages. |

### Notes

- Results default to 20 items per page with a maximum limit of 100, navigable via the 'page' parameter or 'continuation' tokens.
- Search queries support boolean operators (AND, OR, NOT); when searching quoted phrases, wrap them in parentheses with internal spaces: ( "Valley Forge" AND "George Washington" ).
- Date parameters ('start_date' and 'end_date') accept either a four-digit year (YYYY) or standard YYYY-MM-DD formats.
- Use [archives/get-record](get-record.md) with the returned 'na_id' to retrieve comprehensive metadata for a specific record.
- Data comes from National Archives (NARA) Catalog and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/archives/search-records.json`](../../../catalog/models/archives/search-records.json) · Store page: https://www.sandbase.ai/model/archives/search-records
