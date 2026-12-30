# FFIEC HMDA Data Browser Source Status API: pricing, parameters and code examples

`ffiec-cfpb/source-status` · data API · FFIEC HMDA Data Browser · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ffiec-hmda-data-browser.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ffiec-cfpb%2Fsource-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before records_list, to learn the publication id, the file size (pages = size / window) and the expected record count, or on a schedule to detect a new vintage or a rebuilt file.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ffiec-cfpb%2Fsource-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ffiec-cfpb%2Fsource-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ffiec-cfpb/source-status", "year": "2024"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ffiec-cfpb/source-status', {'year': '2024'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ffiec-cfpb/source-status", {
  "year": "2024"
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
	result, err := c.Run(ctx, "ffiec-cfpb/source-status", sandbase.Params{
		"year": "2024",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ffiec-cfpb/source-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lei` | string |  | Twenty-character Legal Entity Identifier of the filer (`leis` parameter; CSV column lei). Pattern: ^[A-Za-z0-9]{20}$.  |
| `year` | string | yes | HMDA activity year. The Data Browser serves 2018 onward (prod-config dataBrowserYears); one year per call.  |
| `msamd` | string |  | Five-digit MSA/MD code (`msamds` parameter; CSV column derived_msa-md), e.g. 16984. Pattern: ^[0-9]{5}$.  |
| `state` | string |  | Two-letter USPS state or territory code as the API's `states` parameter takes it (WY, CA, PR, GU, VI, AS, MP, DC). Pattern: ^[A-Za-z]{2}$.  |
| `county` | string |  | Five-digit county FIPS code (`counties` parameter; CSV column county_code), e.g. 56021. Pattern: ^[0-9]{5}$.  |
| `filters` | object |  | Data filters passed through to the API as query parameters. The API requires at least one and accepts at most two (400 provide-two-or-less-filter-criteria otherwise); when none is given the program sends…  |

## Details

This endpoint returns metadata and cache status for a specific HMDA data segment without downloading raw records. It requires an activity year from 2018 onward paired with a geographic identifier (state, county, or MSA/MD) or a filer LEI, and optionally accepts up to two filter criteria. The response provides the cached CSV download URL, byte size, S3 ETag, publication identifiers, and aggregated record counts.

### Use cases

- Inspect dataset file size and total record counts before paginating data with records-list.
- Poll the publication ID and ETag on a schedule to detect when HMDA data is rebuilt or updated to a new vintage.
- Obtain direct download links to the official pre-generated CSV archive for a specific segment.
- Warm the upstream file cache for an unmaterialized query segment prior to running bulk extraction jobs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ffiec-cfpb/source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"state": "WY", "year": "2024"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `county` | string | No | Five-digit county FIPS code (`counties` parameter; CSV column county_code), e.g. 56021. Pattern: ^[0-9]{5}$. |
| `filters` | object | No | Data filters passed through to the API as query parameters. The API requires at least one and accepts at most two (400 provide-two-or-less-filter-criteria otherwise); when none is given the program sends actions_taken=1,2,3,4,5,6,7,8 (every record). Values are the Data Browser's own codes or labels, comma-separated. |
| `lei` | string | No | Twenty-character Legal Entity Identifier of the filer (`leis` parameter; CSV column lei). Pattern: ^[A-Za-z0-9]{20}$. |
| `msamd` | string | No | Five-digit MSA/MD code (`msamds` parameter; CSV column derived_msa-md), e.g. 16984. Pattern: ^[0-9]{5}$. |
| `state` | string | No | Two-letter USPS state or territory code as the API's `states` parameter takes it (WY, CA, PR, GU, VI, AS, MP, DC). Pattern: ^[A-Za-z]{2}$. |
| `year` | string | Yes | HMDA activity year. The Data Browser serves 2018 onward (prod-config dataBrowserYears); one year per call. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "aggregations": [
    {
      "actions_taken": "2",
      "count": 508,
      "sum": 169200000
    }
  ],
  "content_hash": "dd933af6e546c7209798b2c69744c152-2",
  "etag": "dd933af6e546c7209798b2c69744c152-2",
  "file_id": "d2e1a25925acad45175e4bb33c881f0a",
  "file_url": "https://files.ffiec.cfpb.gov/data-browser/datasets/2024/filtered-queries/one-year/d2e1a25925acad45175e4bb33c881f0a.csv",
  "filters": {
    "actions_taken": "1,2,3,4,5,6,7,8"
  },
  "geography_kind": "state",
  "geography_value": "WY",
  "hash_source": "s3_etag",
  "lei": null,
  "observed_at_ms": 1798476850541,
  "publication_id": "hmda:2024:one-year:d2e1a25925acad45175e4bb33c881f0a:dd933af6e546c7209798b2c69744c152-2",
  "published_at": "2026-12-07T16:16:00Z",
  "query_url": "https://ffiec.cfpb.gov/v2/data-browser-api/view/csv?years=2024&states=WY&actions_taken=1,2,3,4,5,6,7,8",
  "record_count": 21228,
  "retrieved_at": "2026-12-28T16:54:10Z",
  "size_bytes": 8003144,
  "source_url": "https://ffiec.cfpb.gov/data-browser/data/2024?category=states&items=WY&actions_taken=1,2,3,4,5,6,7,8",
  "vintage": "one-year",
  "year": "2024"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `file_url` | Direct HTTPS URL to the cached CSV export file hosted on files.ffiec.cfpb.gov. |
| `publication_id` | Unique string combining the dataset year, vintage, file ID, and ETag hash to identify this specific build. |
| `record_count` | Total integer count of loan records contained in the dataset for the requested filters. |
| `size_bytes` | Size of the cached CSV file in bytes. |
| `etag` | HTTP entity tag of the cached CSV file, typically matching the S3 multipart hash. |
| `published_at` | ISO 8601 UTC timestamp indicating when the cached CSV file was generated. |
| `vintage` | Data release vintage classification, such as one-year. |
| `aggregations[].actions_taken` | HMDA categorical action taken code representing the disposition of the loan or application. |
| `aggregations[].count` | Number of records in the segment associated with the specific action taken code. |
| `aggregations[].sum` | Sum of loan amounts in dollars for the specific action taken code. |

### Notes

- Requests require `year` (2018 or later) and exactly one target entity: `state` (two-letter code), `county` (5-digit FIPS), `msamd` (5-digit code), or `lei` (20-character string).
- The `filters` object accepts up to two criteria; if omitted, the query defaults to `actions_taken=1,2,3,4,5,6,7,8` to include all records.
- If a segment has never been generated, the service starts building the file and returns a retryable `segment_warming` status.
- Use the returned `publication_id` and `record_count` to plan data ingestion windows with [ffiec-cfpb/records-list](records-list.md).
- Data comes from FFIEC HMDA Data Browser and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ffiec-cfpb/source-status.json`](../../../catalog/models/ffiec-cfpb/source-status.json) · Store page: https://www.sandbase.ai/model/ffiec-cfpb/source-status
