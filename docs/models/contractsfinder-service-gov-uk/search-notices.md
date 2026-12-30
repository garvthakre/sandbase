# Contracts Finder (UK) Search Notices API: pricing, parameters and code examples

`contractsfinder-service-gov-uk/search-notices` · data API · Contracts Finder (UK) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/contracts-finder-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=contractsfinder-service-gov-uk%2Fsearch-notices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search UK public sector procurement notices and awards by keyword, CPV code, region, or value. Get notice summaries, match counts, and facet breakdowns.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=contractsfinder-service-gov-uk%2Fsearch-notices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=contractsfinder-service-gov-uk%2Fsearch-notices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "contractsfinder-service-gov-uk/search-notices"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('contractsfinder-service-gov-uk/search-notices', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("contractsfinder-service-gov-uk/search-notices", {});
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
	result, err := c.Run(ctx, "contractsfinder-service-gov-uk/search-notices", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/contractsfinder-service-gov-uk/search-notices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Notices to return in this call.  |
| `cursor` | string |  | Continuation from a previous call's `next_cursor` (the 0-based hit offset). Repeat the same filters. Pattern: ^[0-9]{1,3}$.  |
| `keyword` | string |  | Free text matched by the Contracts Finder search index (title, description, buyer, CPV text). Omit to list everything matching the filters.  |
| `regions` | array |  | Delivery regions (Contracts Finder region names). The source also matches notices published for `Any region` or a containing area.  |
| `statuses` | array |  | Notice statuses to include; omit for all.  |
| `value_to` | number |  | Maximum estimated value in GBP.  |
| `cpv_codes` | array |  | 8-digit CPV codes (without the check digit), e.g. `90910000` for cleaning services; a parent code also matches its children.  |
| `value_from` | number |  | Minimum estimated value in GBP.  |
| `notice_types` | array |  | `contract` (opportunities and awards), `pipeline` (future opportunities), `pre_procurement` (early engagement). Omit for all.  |
| `published_to` | string |  | Latest publication / last-change date, inclusive, `YYYY-MM-DD` (UK date). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `published_from` | string |  | Earliest publication / last-change date, inclusive, `YYYY-MM-DD` (UK date). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API searches UK public sector procurement opportunities and awards published on Contracts Finder. It returns summary records, total match counts, and facet breakdowns by status, notice type, and region based on parameters such as keywords, CPV codes, geographic regions, publication dates, and value thresholds. You can call the endpoint with an empty request body to retrieve the most recent notices across all categories.

### Use cases

- Find active UK public tender opportunities matching specific keywords or CPV codes.
- Monitor contract awards won by specific suppliers or issued by particular public bodies.
- Track upcoming public sector procurement pipelines in selected geographic delivery regions.
- Retrieve contract notice identifiers to fetch full OCDS records via related endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/contractsfinder-service-gov-uk/search-notices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cpv_codes` | array<string> | No | 8-digit CPV codes (without the check digit), e.g. `90910000` for cleaning services; a parent code also matches its children. |
| `cursor` | string | No | Continuation from a previous call's `next_cursor` (the 0-based hit offset). Repeat the same filters. Pattern: ^[0-9]{1,3}$. |
| `keyword` | string | No | Free text matched by the Contracts Finder search index (title, description, buyer, CPV text). Omit to list everything matching the filters. |
| `limit` | number | No | Notices to return in this call. |
| `notice_types` | array<string> | No | `contract` (opportunities and awards), `pipeline` (future opportunities), `pre_procurement` (early engagement). Omit for all. |
| `published_from` | string | No | Earliest publication / last-change date, inclusive, `YYYY-MM-DD` (UK date). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `published_to` | string | No | Latest publication / last-change date, inclusive, `YYYY-MM-DD` (UK date). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `regions` | array<string> | No | Delivery regions (Contracts Finder region names). The source also matches notices published for `Any region` or a containing area. |
| `statuses` | array<string> | No | Notice statuses to include; omit for all. |
| `value_from` | number | No | Minimum estimated value in GBP. |
| `value_to` | number | No | Maximum estimated value in GBP. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": {
    "licence": "Open Government Licence v3.0",
    "licence_url": "https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/",
    "text": "Contains public sector information licensed under the Open Government Licence v3.0. Source: Contracts Finder (https://www.contractsfinder.service.gov.uk)"
  },
  "count": 20,
  "facets": {
    "notice_type": [
      {
        "count": 599728,
        "key": "Contract"
      }
    ],
    "region": [
      {
        "count": 1228,
        "key": "Albania"
      }
    ],
    "status": [
      {
        "count": 632,
        "key": "Open"
      }
    ]
  },
  "has_next": true,
  "next_cursor": "20",
  "observed_at_ms": 1798437929230,
  "offset": 0,
  "query": {
    "cpv_codes": [],
    "cursor": null,
    "keyword": null,
    "limit": 20,
    "notice_types": [],
    "published_from": null,
    "published_to": null,
    "regions": [],
    "statuses": [],
    "value_from": null,
    "value_to": null
  },
  "records": [
    {
      "approach_market_at": null,
      "awarded_at": "2026-08-03T00:00:00+01:00",
      "awarded_supplier": "CFH Docmail Ltd",
      "awarded_to_sme": false,
      "awarded_to_vcse": false,
      "awarded_value": 362664.48,
      "contract_end": "2032-08-31T00:00:00+01:00",
      "contract_start": "2026-09-01T00:00:00+01:00",
      "cpv_codes": [
        "64110000"
      ],
      "cpv_description": "Postal services",
      "deadline": "2026-08-03T00:00:00+01:00",
      "description": "Provision of HYBRID MAIL OFFSITE SOLUTION",
      "is_sub_notice": false,
      "last_updated_at": "2026-12-24T17:50:03Z",
      "location": null,
      "notice_id": "d0be86cf-989d-4af9-8898-2e3c266e9bf5",
      "notice_type": "contract",
      "notice_url": "https://www.contractsfinder.service.gov.uk/Notice/d0be86cf-989d-4af9-8898-2e3c266e9bf5",
      "organisation": "Watford Borough Council",
      "parent_id": null,
      "postcode": null,
      "published_at": "2026-12-24T17:50:03Z",
      "reference": "BIP1099622365",
      "regions": [
        "East of England"
      ],
      "status": "awarded",
      "suitable_for_sme": true,
      "suitable_for_vcse": false,
      "title": "HYBRID MAIL OFFSITE SOLUTION",
      "value_high": null,
      "value_low": 362664.48
    }
  ],
  "source_url": "https://www.contractsfinder.service.gov.uk/api/rest/2/search_notices/json",
  "total": 619671
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of notices matching the query filters across the entire index. |
| `facets.status[].key` | Notice status bucket name, such as Open, Closed, or Awarded. |
| `facets.status[].count` | Number of matching notices belonging to the specified status bucket. |
| `records[].notice_id` | Unique UUID identifying the notice on Contracts Finder. |
| `records[].organisation` | Name of the public sector buying organization that issued the notice. |
| `records[].awarded_supplier` | Name of the winning supplier, or null if the contract is not awarded. |
| `records[].awarded_value` | Final awarded contract value in GBP. |
| `records[].deadline` | Tender submission deadline as an ISO 8601 timestamp with timezone offset. |
| `records[].suitable_for_sme` | Boolean flag indicating whether the contract opportunity is flagged as suitable for small and medium enterprises. |
| `records[].location` | Geographic coordinate object containing latitude and longitude floats, or null if unmapped. |

### Notes

- Pagination uses offset-based cursor strings passed via `cursor` using the value returned in `next_cursor`, with a maximum query limit of 1000 total accessible hits.
- Date filters `published_from` and `published_to` require UK calendar dates in `YYYY-MM-DD` format and match either first publication or last notifiable change.
- A request matching zero notices returns an HTTP 200 with an empty `records` list, a `total` of 0, and `has_next` set to false.
- Use `records[].notice_id` with [contractsfinder-service-gov-uk/get-notice](get-notice.md) to retrieve full OCDS details for a specific notice.
- Data comes from Contracts Finder (UK) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/contractsfinder-service-gov-uk/search-notices.json`](../../../catalog/models/contractsfinder-service-gov-uk/search-notices.json) · Store page: https://www.sandbase.ai/model/contractsfinder-service-gov-uk/search-notices
