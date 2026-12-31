# National Archives (NARA) Catalog 1950 Census Search API: pricing, parameters and code examples

`archives/search-1950-census` · data API · National Archives (NARA) Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-archives-nara-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=archives%2Fsearch-1950-census#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding a person or household in the 1950 US federal census for genealogy or family history research; the only free, full-name-indexed US federal census.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=archives%2Fsearch-1950-census#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=archives%2Fsearch-1950-census#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "archives/search-1950-census", "name": "BOKEY GLADKS"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('archives/search-1950-census', {'name': 'BOKEY GLADKS'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("archives/search-1950-census", {
  "name": "BOKEY GLADKS"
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
	result, err := c.Run(ctx, "archives/search-1950-census", sandbase.Params{
		"name": "BOKEY GLADKS",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/archives/search-1950-census` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string | yes | Name to search, e.g. a surname or 'first last'. Matching is fuzzy and ranks pages by relevance.  |
| `page` | number |  | 1-based page number; only the first 10,000 matches are reachable.  |
| `limit` | number |  | Schedule pages per result page (default 20, max 100).  |
| `state` | string |  | Optional two-letter state or territory abbreviation (e.g. VT, NY, PR, GU). Pattern: ^[A-Za-z]{2}$.  |
| `county` | string |  | Optional county or independent city name (e.g. Chittenden). Use with state.  |
| `continuation` | string |  | Opaque continuation cursor returned by the previous page.  |
| `enumeration_district` | string |  | Optional enumeration district number (e.g. 4-1). Use with state.  |

## Details

This API searches the 1950 US federal census name index and returns matching population schedule pages. Each result provides full household context by listing all names and line numbers recorded on the sheet, alongside geographic metadata and direct image links. Queries require a search name and can optionally be filtered by state abbreviation, county, and enumeration district.

### Use cases

- Locating individuals and families in the 1950 US census using full or partial name searches.
- Reviewing entire household rosters and neighbors on a census sheet once a person of interest is found.
- Narrowing ambiguous or common names by specifying state, county, or enumeration district.
- Retrieving direct high-resolution image and IIIF manifest URLs for document preservation and display.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/archives/search-1950-census" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "BOKEY GLADKS"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque continuation cursor returned by the previous page. |
| `county` | string | No | Optional county or independent city name (e.g. Chittenden). Use with state. |
| `enumeration_district` | string | No | Optional enumeration district number (e.g. 4-1). Use with state. |
| `limit` | number | No | Schedule pages per result page (default 20, max 100). |
| `name` | string | Yes | Name to search, e.g. a surname or 'first last'. Matching is fuzzy and ranks pages by relevance. |
| `page` | number | No | 1-based page number; only the first 10,000 matches are reachable. |
| `state` | string | No | Optional two-letter state or territory abbreviation (e.g. VT, NY, PR, GU). Pattern: ^[A-Za-z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "ai_names": [
        {
          "line": 1,
          "name": "BOKEY GLADKS"
        }
      ],
      "county": "Chittenden",
      "enumeration_district": "4-1",
      "iiif_info_url": "https://1950census.archives.gov/iiif/2/1950census%2F43290879-Vermont%2F43290879-Vermont-160937%2F43290879-Vermont-160937-0012.jpg/info.json",
      "image_url": "https://1950census.archives.gov/iiif/2/1950census%2F43290879-Vermont%2F43290879-Vermont-160937%2F43290879-Vermont-160937-0012.jpg/full/full/0/default.jpg",
      "matched_names": [
        "BOKEY GLADKS"
      ],
      "reservation": null,
      "schedule_id": "6101719",
      "state": "Vermont",
      "state_abbr": "VT",
      "user_transcriptions": [
        {
          "line": 1,
          "name": "Gladys Gokey"
        }
      ],
      "viewer_url": "https://1950census.archives.gov/search/?scheduleId=6101719"
    }
  ],
  "page": 1,
  "total": 10000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].schedule_id` | Unique string identifier for the census population schedule page. |
| `items[].enumeration_district` | Census enumeration district designation assigned to the geographic area. |
| `items[].image_url` | Direct URL to the full-size JPEG image of the original census schedule page. |
| `items[].viewer_url` | Web page URL for viewing the census page interactively on the National Archives site. |
| `items[].matched_names[]` | Strings from the document's machine index or volunteer transcriptions that triggered the search match. |
| `items[].ai_names[].name` | Person name detected on the census schedule via automated optical character recognition. |
| `items[].ai_names[].line` | Line number on the census form corresponding to the detected name. |
| `items[].user_transcriptions[].name` | Volunteer-submitted or corrected person name recorded for the line entry. |
| `total` | Total count of matching census pages found, capped at a maximum of 10,000 reachable records. |

### Notes

- Pagination is handled using 1-based `page` numbers (accessible up to 10,000 matches) or through opaque `continuation` cursors.
- Page size defaults to 20 results and can be adjusted up to a maximum of 100 via the `limit` parameter.
- Filtering by `county` or `enumeration_district` requires providing the two-letter `state` abbreviation.
- To look up a specific sheet directly using an existing identifier, use [archives/get-1950-census-page](get-1950-census-page.md).
- Data comes from National Archives (NARA) Catalog and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/archives/search-1950-census.json`](../../../catalog/models/archives/search-1950-census.json) · Store page: https://www.sandbase.ai/model/archives/search-1950-census
