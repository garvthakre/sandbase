# Breezy HR career portals List Positions API: pricing, parameters and code examples

`breezy/list-positions` · data API · Breezy HR career portals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/breezy-hr-career-portals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=breezy%2Flist-positions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here with the employer's Breezy slug (the <slug> in https://<slug>.breezy.hr) or a pasted board URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=breezy%2Flist-positions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=breezy%2Flist-positions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "breezy/list-positions", "slug": "betterme"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('breezy/list-positions', {'slug': 'betterme'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("breezy/list-positions", {
  "slug": "betterme"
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
	result, err := c.Run(ctx, "breezy/list-positions", sandbase.Params{
		"slug": "betterme",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/breezy/list-positions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted board or posting URL on <slug>.breezy.hr; the slug is taken from the host. Pattern: ^https?://[A-Za-z0-9-]+\.breezy\.hr(/\|$).  |
| `slug` | string |  | The employer's Breezy slug: the subdomain of the board, e.g. kickstart-accounting-inc for https://kickstart-accounting-inc.breezy.hr. Exactly one of slug or url. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$.  |
| `limit` | number |  | Items per page (default 50).  |
| `offset` | number |  | Index of the first matched item to return (default 0); pass next_offset from the previous page.  |
| `country` | string |  | Keep positions with a location in this country (ISO 3166-1 alpha-2, or worldwide). Pattern: ^([A-Za-z]{2}\|worldwide)$.  |
| `keyword` | string |  | Case-insensitive substring filter on the title (and on the description when include_description is set). Applied by this program: the feed accepts no filters.  |
| `department` | string |  | Keep positions whose department equals this (case-insensitive). Departments are listed by get_board.  |
| `remote_type` | string |  | Keep positions whose remote type equals this: remote (fully remote, no location restrictions) or remote-location (fully remote within the listed locations). Pattern: ^[a-z][a-z-]{0,39}$.  |
| `employment_type` | string |  | Keep positions of this employment type id (case-insensitive): fullTime, partTime, contract, temporary, other. Pattern: ^[A-Za-z]{1,40}$.  |
| `include_description` | boolean |  | Request the feed with verbose=true and return description_html and description_text per item. Default false (the descriptions multiply the payload size).  |

## Details

Returns a filtered and paginated list of published job positions from an employer's Breezy HR job board. Requests require either the company's Breezy subdomain slug or the full career board URL. Optional parameters allow client-side filtering by keyword, department, employment type, country, and remote work policy.

### Use cases

- Ingest an employer's active job openings into a custom careers page or job board aggregator.
- Monitor specific departments or roles within an organization for new employment openings.
- Filter an employer's job listings to identify fully remote opportunities eligible in specific countries.
- Extract position IDs to retrieve detailed application questionnaires and form requirements using the get-position endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/breezy/list-positions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "betterme"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Keep positions with a location in this country (ISO 3166-1 alpha-2, or worldwide). Pattern: ^([A-Za-z]{2}/worldwide)$. |
| `department` | string | No | Keep positions whose department equals this (case-insensitive). Departments are listed by get_board. |
| `employment_type` | string | No | Keep positions of this employment type id (case-insensitive): fullTime, partTime, contract, temporary, other. Pattern: ^[A-Za-z]{1,40}$. |
| `include_description` | boolean | No | Request the feed with verbose=true and return description_html and description_text per item. Default false (the descriptions multiply the payload size). |
| `keyword` | string | No | Case-insensitive substring filter on the title (and on the description when include_description is set). Applied by this program: the feed accepts no filters. |
| `limit` | number | No | Items per page (default 50). |
| `offset` | number | No | Index of the first matched item to return (default 0); pass next_offset from the previous page. |
| `remote_type` | string | No | Keep positions whose remote type equals this: remote (fully remote, no location restrictions) or remote-location (fully remote within the listed locations). Pattern: ^[a-z][a-z-]{0,39}$. |
| `slug` | string | No | The employer's Breezy slug: the subdomain of the board, e.g. kickstart-accounting-inc for https://kickstart-accounting-inc.breezy.hr. Exactly one of slug or url. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$. |
| `url` | string | No | A pasted board or posting URL on <slug>.breezy.hr; the slug is taken from the host. Pattern: ^https?://[A-Za-z0-9-]+\.breezy\.hr(//$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "board_url": "https://betterme.breezy.hr/",
  "company": {
    "logo_url": null,
    "multiple_locations_enabled": true,
    "name": "BetterMe",
    "slug": "betterme"
  },
  "count": 8,
  "items": [
    {
      "apply_url": "https://betterme.breezy.hr/p/28a704e89a5e-ai-sound-designer-freelance/apply",
      "department": "Content",
      "description_html": null,
      "description_text": null,
      "employment_type": {
        "id": "partTime",
        "name": "Part-Time"
      },
      "friendly_id": "28a704e89a5e-ai-sound-designer-freelance",
      "id": "28a704e89a5e",
      "location": {
        "city": "Kyiv",
        "country_code": "UA",
        "country_name": "Ukraine",
        "id": "05d079510e25",
        "is_remote": true,
        "name": "Kyiv, UA",
        "primary": true,
        "remote_label": "Fully remote, no location restrictions",
        "remote_type": "remote",
        "state_code": null,
        "state_name": null,
        "street_address": null
      },
      "locations": [
        {
          "city": "Kyiv",
          "country_code": "UA",
          "country_name": "Ukraine",
          "id": "05d079510e25",
          "is_remote": true,
          "name": "Kyiv, UA",
          "primary": true,
          "remote_label": "Fully remote, no location restrictions",
          "remote_type": "remote",
          "state_code": null,
          "state_name": null,
          "street_address": null
        }
      ],
      "published_date": "2026-12-23T14:10:09.314Z",
      "salary": null,
      "title": "AI Sound Designer (Freelance)",
      "url": "https://betterme.breezy.hr/p/28a704e89a5e-ai-sound-designer-freelance"
    }
  ],
  "limit": 50,
  "matched": 8,
  "next_offset": null,
  "observed_at_ms": 1798442090723,
  "offset": 0,
  "slug": "betterme",
  "source_url": "https://betterme.breezy.hr/json",
  "total": 8
}
```

### Response fields

| Field | Meaning |
|---|---|
| `company.name` | The display name of the employer hosting the job board. |
| `items[].id` | The unique hex identifier for the job position, used when querying position details. |
| `items[].title` | The advertised job title for the position. |
| `items[].apply_url` | The direct URL to the candidate application form on Breezy HR. |
| `items[].employment_type.id` | The normalized identifier for the contract type, such as 'fullTime', 'partTime', 'contract', or 'temporary'. |
| `items[].location.country_code` | The ISO 3166-1 alpha-2 country code for the primary job location. |
| `items[].location.is_remote` | Boolean indicating whether the position allows remote work. |
| `items[].published_date` | The ISO 8601 UTC timestamp when the job position was published. |
| `matched` | The total number of job postings matching the supplied filter criteria before paging. |
| `next_offset` | The integer offset to pass into the next request for pagination, or null if no further pages exist. |

### Notes

- You must provide exactly one of `slug` (the subdomain from `<slug>.breezy.hr`) or `url` (the full board or posting URL).
- Pagination is handled via `offset` and `limit`, with `next_offset` providing the starting index for the next page.
- Job descriptions are excluded by default to reduce payload size; set `include_description` to true to populate `description_html` and `description_text`.
- Use [breezy/get-board](get-board.md) to look up valid department names, or [breezy/get-position](get-position.md) to retrieve full application form questions using an item's `id`.
- Data comes from Breezy HR career portals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/breezy/list-positions.json`](../../../catalog/models/breezy/list-positions.json) · Store page: https://www.sandbase.ai/model/breezy/list-positions
