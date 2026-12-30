# Regulations.gov Docket Comment Counts API: pricing, parameters and code examples

`regulations/docket-comment-counts` · data API · Regulations.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/regulations-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=regulations%2Fdocket-comment-counts#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Get posted and received comment counts, basic metadata, and validity status for up to 10 Regulations.gov dockets by submitting an array of docket IDs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=regulations%2Fdocket-comment-counts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=regulations%2Fdocket-comment-counts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "regulations/docket-comment-counts", "docket_ids": ["EPA-HQ-OAR-2024-0358"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('regulations/docket-comment-counts', {'docket_ids': ['EPA-HQ-OAR-2024-0358']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("regulations/docket-comment-counts", {
  "docket_ids": [
    "EPA-HQ-OAR-2024-0358"
  ]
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
	result, err := c.Run(ctx, "regulations/docket-comment-counts", sandbase.Params{
		"docket_ids": []any{"EPA-HQ-OAR-2024-0358"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/regulations/docket-comment-counts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `docket_ids` | array | yes | 1 to 10 distinct docket ids.  |

## Details

This API returns public comment totals for up to 10 Regulations.gov docket identifiers in a single request. It validates whether each docket actually exists and reports both posted and received comment counts along with basic docket metadata. Requests require a JSON object containing an array of 1 to 10 docket ID strings.

### Use cases

- Verify whether docket IDs extracted from Federal Register notices correspond to real Regulations.gov dockets.
- Monitor public engagement levels by comparing received comment counts against posted comment counts.
- Batch-check comment totals across multiple agency rulemakings without querying each docket endpoint individually.
- Clean and filter internal regulatory datasets by flagging invalid or mistyped docket identifiers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/regulations/docket-comment-counts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"docket_ids": ["EPA-HQ-OAR-2024-0358"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `docket_ids` | array<string> | Yes | 1 to 10 distinct docket ids. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dockets": [
    {
      "agency_id": "EPA",
      "comments_posted_count": 21,
      "comments_received_count": 26,
      "docket_id": "EPA-HQ-OAR-2024-0358",
      "docket_type": "Rulemaking",
      "found": true,
      "title": "Reconsideration of Oil and Natural Gas Sector Climate Review Final Rule",
      "url": "https://www.regulations.gov/docket/EPA-HQ-OAR-2024-0358"
    }
  ],
  "found_count": 1,
  "missing_docket_ids": [],
  "observed_at_ms": 1798476745404
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dockets[].docket_id` | The docket identifier string requested in the input. |
| `dockets[].found` | Boolean flag showing whether the docket exists in Regulations.gov. |
| `dockets[].agency_id` | Short code or acronym of the federal agency that manages the docket. |
| `dockets[].comments_posted_count` | Total number of submitted comments that have been reviewed and publicly posted. |
| `dockets[].comments_received_count` | Total number of comments received by the agency, including those not yet posted. |
| `dockets[].docket_type` | Category of the docket, such as Rulemaking or Nonrulemaking. |
| `dockets[].title` | Official title of the docket. |
| `dockets[].url` | Direct link to the docket on the Regulations.gov website. |
| `found_count` | Total number of submitted docket IDs that were confirmed to exist. |
| `observed_at_ms` | Timestamp in milliseconds since the Unix epoch indicating when the counts were retrieved. |

### Notes

- Input arrays must contain between 1 and 10 distinct docket ID strings.
- Invalid or non-existent docket IDs return an object with found set to false and null comment counts; the request only fails with a not_found error if none of the provided IDs exist.
- For complete metadata on a verified docket, use [regulations/docket](docket.md), or retrieve individual submissions via [regulations/comments](comments.md).
- Data comes from Regulations.gov and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/regulations/docket-comment-counts.json`](../../../catalog/models/regulations/docket-comment-counts.json) · Store page: https://www.sandbase.ai/model/regulations/docket-comment-counts
