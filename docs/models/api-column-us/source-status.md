# Column public notices Source Status API: pricing, parameters and code examples

`api-column-us/source-status` · data API · Column public notices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/column-public-notices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=api-column-us%2Fsource-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before or between records_list sweeps, to see whether the segment changed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=api-column-us%2Fsource-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=api-column-us%2Fsource-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "api-column-us/source-status"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('api-column-us/source-status', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("api-column-us/source-status", {});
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
	result, err := c.Run(ctx, "api-column-us/source-status", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/api-column-us/source-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `state` | string |  | US state name exactly as Column indexes it (`facets` with facet=state lists the 54 values, e.g. `Montana`, `Texas`, `DC`).  |
| `noticetype` | string |  | Notice type exactly as Column indexes it (`facets` with facet=noticetype lists them, e.g. `Request for Proposal`, `Invitation to Bid`, `RFQ (Request for Qualifications)`).  |
| `published_to` | string |  | Latest run date (UTC calendar day, inclusive). Not before published_from. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `published_from` | string |  | Earliest run date (UTC calendar day, inclusive). Narrow the window when a segment hits Column's 10,000-result cap. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This endpoint evaluates the current state and version of a public notice segment defined by state, notice type, and an optional publication date window. It inspects all matching records across upstream pages to calculate a canonical SHA-256 publication ID, total notice counts, record counts, and date boundaries. Use this data to determine whether a segment has changed before initiating bulk extractions.

### Use cases

- Check whether a segment has updated before scheduling a full extraction using [api-column-us/records-list](records-list.md).
- Obtain a stable publication ID to pin pagination cursors during multi-page record harvesting.
- Monitor total notice and record counts for specific notice categories like Requests for Proposal within a state.
- Identify whether a segment is approaching the 10,000-result cap so date windows can be subdivided accordingly.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/api-column-us/source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `noticetype` | string | No | Notice type exactly as Column indexes it (`facets` with facet=noticetype lists them, e.g. `Request for Proposal`, `Invitation to Bid`, `RFQ (Request for Qualifications)`). |
| `published_from` | string | No | Earliest run date (UTC calendar day, inclusive). Narrow the window when a segment hits Column's 10,000-result cap. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `published_to` | string | No | Latest run date (UTC calendar day, inclusive). Not before published_from. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `state` | string | No | US state name exactly as Column indexes it (`facets` with facet=state lists the 54 values, e.g. `Montana`, `Texas`, `DC`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "canonical": "sha256(join(sort(id\\tpublishedtimestamp\\ttext), \\n))",
  "newest_posted_at": "2027-01-12",
  "notice_count": 936,
  "observed_at_ms": 1798473395062,
  "oldest_posted_at": "2022-12-21",
  "publication_id": "c98d0c453a36312130423a3310bc4fdcbd26327c57520da16b94fa8d8ad6757c",
  "record_count": 2099,
  "retrieved_at": "2026-12-28T15:56:35Z",
  "segment": {
    "noticetype": "Request for Proposal",
    "published_from": null,
    "published_to": null,
    "state": "Montana"
  },
  "source_url": "https://api.column.us/v1/column/default/search/public-notices",
  "upstream_bytes": 5697748,
  "upstream_pages": 3
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_id` | Hex-encoded SHA-256 checksum of sorted (id, publishedtimestamp, text) tuples representing the segment's current dataset version. |
| `record_count` | Total number of individual publication records located in the segment. |
| `notice_count` | Total number of unique notices represented across all records in the segment. |
| `newest_posted_at` | Publication date of the most recent notice run found in the segment, formatted as YYYY-MM-DD. |
| `oldest_posted_at` | Publication date of the earliest notice run found in the segment, formatted as YYYY-MM-DD. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds marking when the segment scan finished. |
| `upstream_pages` | Total count of 1,000-record pages fetched from the source to compute segment status. |
| `upstream_bytes` | Total payload size downloaded from the source during the scan, measured in bytes. |
| `segment.state` | The target US state name assigned to the segment filter. |

### Notes

- Valid state and notice type values must match upstream indexing exactly; retrieve valid names using [api-column-us/facets](facets.md).
- Date parameters `published_from` and `published_to` require UTC calendar days formatted as `YYYY-MM-DD`.
- Narrow the date parameters if the segment approaches Column's 10,000-result limit.
- The generated `publication_id` corresponds directly to the version identifier used to pin cursors in [api-column-us/records-list](records-list.md).
- Data comes from Column public notices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/api-column-us/source-status.json`](../../../catalog/models/api-column-us/source-status.json) · Store page: https://www.sandbase.ai/model/api-column-us/source-status
