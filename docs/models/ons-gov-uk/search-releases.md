# ONS Search Releases API: pricing, parameters and code examples

`ons-gov-uk/search-releases` · data API · ONS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ons.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ons-gov-uk%2Fsearch-releases#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

"When is the next CPI release?" -> query "consumer price inflation", release_type upcoming, sort release_date_asc.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ons-gov-uk%2Fsearch-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ons-gov-uk%2Fsearch-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ons-gov-uk/search-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ons-gov-uk/search-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ons-gov-uk/search-releases", {});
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
	result, err := c.Run(ctx, "ons-gov-uk/search-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ons-gov-uk/search-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Sort.  |
| `limit` | number |  | Limit.  |
| `query` | string |  | Query.  |
| `offset` | number |  | Offset.  |
| `release_type` | string |  | Release type.  |

## Details

Searches the UK Office for National Statistics (ONS) release calendar for upcoming, published, or cancelled statistical releases. It returns release records with scheduled publication dates, publication status flags, date change histories, and overall breakdown totals. Queries can be filtered by release type, sorted by release date, and paginated.

### Use cases

- Find the scheduled publication date for upcoming inflation or labor market releases.
- Monitor whether scheduled economic releases have been postponed or cancelled.
- Retrieve historical releases and their publication URLs matching specific keywords.
- Count the total number of provisional versus confirmed statistical releases on the calendar.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ons-gov-uk/search-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |
| `query` | string | No | Query. |
| `release_type` | string | No | Release type. |
| `sort` | string | No | Sort. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breakdown": {
    "cancelled": 326,
    "confirmed": 341,
    "provisional": 59,
    "published": 9339,
    "total": 400
  },
  "count": 10,
  "limit": 10,
  "next_offset": 10,
  "observed_at_ms": 1798474902539,
  "offset": 0,
  "query": null,
  "release_type": "upcoming",
  "releases": [
    {
      "cancelled": false,
      "census": false,
      "date_changes": [],
      "finalised": true,
      "postponed": false,
      "published": false,
      "release_date": "2027-01-06T09:30:00.000Z",
      "slug": "totalwealthandpensionwealthingreatbritainjuly2006tojune2016andapril2014tomarch2022",
      "summary": "This release applies the updated Defined Benefit pension methodology first applied to April 2020 to March 2022 (Round 8) estimates across all rounds of the W...",
      "title": " Total wealth and pension wealth in Great Britain: July 2006 to June 2016 and April 2014 to March 2022",
      "uri": "/releases/totalwealthandpensionwealthingreatbritainjuly2006tojune2016andapril2014tomarch2022",
      "url": "https://www.ons.gov.uk/releases/totalwealthandpensionwealthingreatbritainjuly2006tojune2016andapril2014tomarch2022"
    }
  ],
  "source_url": "https://api.beta.ons.gov.uk/v1/search/releases?release-type=type-upcoming&sort=release_date_asc&limit=10&offset=0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `breakdown.confirmed` | Number of upcoming releases with a confirmed publication date. |
| `breakdown.provisional` | Number of upcoming releases with a provisional, unfinalised publication date. |
| `next_offset` | Offset value to pass in the next request to retrieve the next page of results. |
| `releases[].title` | Official title of the statistical release. |
| `releases[].release_date` | Scheduled or actual publication timestamp in ISO 8601 UTC format. |
| `releases[].finalised` | Boolean indicating whether the publication date and time have been locked and confirmed. |
| `releases[].postponed` | Boolean indicating whether the release was delayed past its originally planned date. |
| `releases[].date_changes` | List of historical date changes and reasons for any reschedules. |
| `releases[].url` | Direct URL to the release landing page on the ONS website. |

### Notes

- Pagination is handled via `limit` and `offset` parameters, with `next_offset` showing the offset for the next page.
- The `sort` parameter supports values like `release_date_asc` to sort chronologically from the nearest upcoming date.
- For full metadata and associated datasets of an individual release, query the [ons-gov-uk/release](release.md) endpoint using the release slug or URI.
- Data comes from ONS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ons-gov-uk/search-releases.json`](../../../catalog/models/ons-gov-uk/search-releases.json) · Store page: https://www.sandbase.ai/model/ons-gov-uk/search-releases
