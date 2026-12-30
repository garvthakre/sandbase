# Contracts Finder (UK) Notices by Date API: pricing, parameters and code examples

`contractsfinder-service-gov-uk/notices-by-date` · data API · Contracts Finder (UK) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/contracts-finder-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=contractsfinder-service-gov-uk%2Fnotices-by-date#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for 'what was published on Contracts Finder between X and Y' or to harvest the feed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=contractsfinder-service-gov-uk%2Fnotices-by-date#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=contractsfinder-service-gov-uk%2Fnotices-by-date#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "contractsfinder-service-gov-uk/notices-by-date", "published_from": "2023-03-01T09:00:00", "published_to": "2023-03-01T12:00:00"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('contractsfinder-service-gov-uk/notices-by-date', {'published_from': '2023-03-01T09:00:00', 'published_to': '2023-03-01T12:00:00'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("contractsfinder-service-gov-uk/notices-by-date", {
  "published_from": "2023-03-01T09:00:00",
  "published_to": "2023-03-01T12:00:00"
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
	result, err := c.Run(ctx, "contractsfinder-service-gov-uk/notices-by-date", sandbase.Params{
		"published_from": "2023-03-01T09:00:00",
		"published_to": "2023-03-01T12:00:00",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/contractsfinder-service-gov-uk/notices-by-date` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Releases per call (the source's `limit`).  |
| `cursor` | string |  | `next_cursor` from the previous call with the same window, stages and limit. Pattern: ^[A-Za-z0-9=]{1,300}$.  |
| `stages` | array |  | OCDS stages to return; omit for all.  |
| `published_to` | string | yes | Window end, UK local time; must not be before `published_from`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}(:[0-9]{2})?)?$.  |
| `published_from` | string | yes | Window start, UK local time, e.g. `2026-10-13` or `2026-10-13T09:00`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}(:[0-9]{2})?)?$.  |

## Details

This API retrieves Open Contracting Data Standard (OCDS) notices published or updated on the UK Contracts Finder service within a specified time window. Results are ordered newest first and contain normalised details including titles, buyers, procurement stages, values, and award records. Requests require UK local time boundaries and can optionally be filtered by procurement stages.

### Use cases

- Harvest newly published or amended UK public sector contract notices on an automated schedule.
- Track contract awards and supplier selections announced during a specific business day.
- Monitor upcoming tender deadlines and opportunities released within a given time range.
- Ingest historical procurement activity for analysis using cursor-based window traversal.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/contractsfinder-service-gov-uk/notices-by-date" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"published_from": "2023-03-01T09:00:00", "published_to": "2023-03-01T12:00:00"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from the previous call with the same window, stages and limit. Pattern: ^[A-Za-z0-9=]{1,300}$. |
| `limit` | number | No | Releases per call (the source's `limit`). |
| `published_from` | string | Yes | Window start, UK local time, e.g. `2026-10-13` or `2026-10-13T09:00`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}(:[0-9]{2})?)?$. |
| `published_to` | string | Yes | Window end, UK local time; must not be before `published_from`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}(:[0-9]{2})?)?$. |
| `stages` | array<string> | No | OCDS stages to return; omit for all. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": {
    "licence": "Open Government Licence v3.0",
    "licence_url": "https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/",
    "text": "Contains public sector information licensed under the Open Government Licence v3.0. Source: Contracts Finder (https://www.contractsfinder.service.gov.uk)"
  },
  "count": 100,
  "has_next": true,
  "license": "http://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/",
  "next_cursor": "cHVibGlzaGVkRnJvbT0yMDIzLTAzLTAxVDA5OjAwOjAwfHB1Ymxpc2hlZFRvPTIwMjMtMDMtMDFUMTI6MDA6MDB8bGltaXQ9MTAwfG5leHRDdXJzb3I9NTE1NDc3",
  "observed_at_ms": 1798442654071,
  "package_published_at": "2023-03-01T11:59:05Z",
  "query": {
    "cursor": null,
    "limit": 100,
    "published_from": "2023-03-01T09:00:00",
    "published_to": "2023-03-01T12:00:00",
    "stages": []
  },
  "records": [
    {
      "additional_classifications": [],
      "awards": [
        {
          "contract_end": "2026-02-12T23:59:59Z",
          "contract_start": "2023-02-13T00:00:00Z",
          "date": "2023-02-15T00:00:00Z",
          "description": null,
          "id": "ocds-b5fd17-7ce7b080-fd2b-41b2-b7f0-75863dec8643-1",
          "published_at": "2023-03-01T11:59:05Z",
          "status": "active",
          "suppliers": [
            {
              "address": "Solar House, Fieldhouse Lane, Marlow, Buckinghamshire, United Kingdom, SL7 1LW",
              "id": "GB-COH-02174990",
              "identifier": {
                "id": "02174990",
                "scheme": "GB-COH"
              },
              "name": "Softcat PLC",
              "scale": "large",
              "vcse": false
            }
          ],
          "value": {
            "amount": 324924,
            "currency": "GBP"
          }
        }
      ],
      "buyer": {
        "address": {
          "country": "England",
          "locality": "ST ALBANS",
          "postal_code": "AL13JE",
          "region": null,
          "street": "District Council Offices Civic Centre"
        },
        "contact": {
          "email": "procurement@stalbans.gov.uk",
          "name": "John Patrick",
          "telephone": "01727819306",
          "url": null
        },
        "id": "GB-SRS-sid4gov.cabinetoffice.gov.uk/CsAa8ngp",
        "name": "St Albans City & District",
        "url": null
      },
      "classification": {
        "code": "48445000",
        "description": "Customer Relation Management software package",
        "scheme": "CPV"
      },
      "contract_end": "2026-02-12T23:59:59Z",
      "contract_start": "2023-02-13T00:00:00Z",
      "deadline": "2023-01-10T17:00:00Z",
      "delivery_locations": [
        {
          "country": "United Kingdom",
          "postal_code": null,
          "region": "South East"
        }
      ],
      "description": "Salesforce licences allow staff to use the Salesforce platform upon which the Arcus products are built. The salesforce licences that the council uses are Ser...",
      "documents": [
        {
          "description": "Awarded contract notice on Contracts Finder",
          "format": "text/html",
          "id": "1",
          "published_at": "2023-03-01T11:59:05Z",
          "section": "award",
          "title": null,
          "type": "awardNotice",
          "url": "https://www.contractsfinder.service.gov.uk/Notice/6b97a334-4b46-4a60-95d0-0a513f18d282"
        }
      ],
      "main_category": "services",
      "min_value": null,
      "notice_id": "6b97a334-4b46-4a60-95d0-0a513f18d282",
      "notice_url": "https://www.contractsfinder.service.gov.uk/Notice/6b97a334-4b46-4a60-95d0-0a513f18d282",
      "ocid": "ocds-b5fd17-7ce7b080-fd2b-41b2-b7f0-75863dec8643",
      "procurement_method": "selective",
      "procurement_method_details": "Call-off from a framework agreement",
      "published_at": null,
      "reference": "2201075",
      "release_date": "2023-03-01T11:59:05Z",
      "release_id": "6b97a334-4b46-4a60-95d0-0a513f18d282-619923",
      "status": "complete",
      "suitable_for_sme": false,
      "suitable_for_vcse": false,
      "tags": [
        "award"
      ],
      "title": "Salesforce Licences for Customer Portal and CRM",
      "value": {
        "amount": 324924,
        "currency": "GBP"
      }
    }
  ],
  "source_url": "https://www.contractsfinder.service.gov.uk/Published/Notices/OCDS/Search?publishedFrom=2023-03-01T09%3A00%3A00&publishedTo=2023-03-01T12%3A00%3A00&limit=100"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of notice records returned in the current response page. |
| `has_next` | Boolean flag indicating whether additional records exist in the current query window. |
| `next_cursor` | Opaque pagination token required to fetch the subsequent page of releases for the same parameters. |
| `records[].notice_id` | Unique UUID identifying the notice on Contracts Finder. |
| `records[].ocid` | Open Contracting Data Standard identifier linking all releases belonging to the same contracting process. |
| `records[].release_date` | ISO 8601 UTC timestamp recording when this specific notice release was published or updated. |
| `records[].buyer.name` | Official organization name of the public sector entity procuring the contract. |
| `records[].value.amount` | Total estimated or awarded contract monetary value represented as an integer or float. |
| `records[].awards[].suppliers[].name` | Legal trading name of the awarded supplier organization. |
| `records[].documents[].url` | Direct URL pointing to the web page or associated documentation on Contracts Finder. |

### Notes

- Time inputs (`published_from` and `published_to`) use UK local time (GMT/BST) in `YYYY-MM-DD` or `YYYY-MM-DDTHH:MM[:SS]` format; entering a date without a time sets it to midnight at the start of that day.
- Pagination uses `next_cursor`, which must be passed back with the exact same `published_from`, `published_to`, `stages`, and `limit` values as the initial request.
- The endpoint returns up to 100 records per call; if no notices match the specified window, an empty `records` array is returned.
- To look up the complete current state of a single notice by its identifier, use [contractsfinder-service-gov-uk/get-notice](get-notice.md).
- Data comes from Contracts Finder (UK) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/contractsfinder-service-gov-uk/notices-by-date.json`](../../../catalog/models/contractsfinder-service-gov-uk/notices-by-date.json) · Store page: https://www.sandbase.ai/model/contractsfinder-service-gov-uk/notices-by-date
