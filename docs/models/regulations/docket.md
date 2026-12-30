# Regulations.gov Docket API: pricing, parameters and code examples

`regulations/docket` · data API · Regulations.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/regulations-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=regulations%2Fdocket#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

You have a docket id (from a Federal Register notice, `dockets`, `documents` or `federal_register_lookup`) and want its title, abstract, RIN and how many comments the docket holds.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=regulations%2Fdocket#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=regulations%2Fdocket#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "regulations/docket", "docket_id": "EPA-HQ-OAR-2024-0358"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('regulations/docket', {'docket_id': 'EPA-HQ-OAR-2024-0358'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("regulations/docket", {
  "docket_id": "EPA-HQ-OAR-2024-0358"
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
	result, err := c.Run(ctx, "regulations/docket", sandbase.Params{
		"docket_id": "EPA-HQ-OAR-2024-0358",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/regulations/docket` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://www.regulations.gov/docket/{docketId} URL; alternative to `docket_id`.  |
| `docket_id` | string |  | Regulations.gov docket id, e.g. `EPA-HQ-OAR-2024-0358`. Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]{1,79}$.  |

## Details

This API returns core metadata and aggregate activity metrics for a single federal docket, including its title, abstract, managing agency, and total comment volume. It requires either a Regulations.gov docket ID or a direct docket page URL as input.

### Use cases

- Check the total count of publicly posted versus total received comments for a rulemaking proceeding.
- Retrieve the formal title, abstract, and administering agency for a docket referenced in a Federal Register notice.
- Verify whether a docket is categorized as a Rulemaking or Nonrulemaking action along with its associated RIN.
- Track updates to an active proceeding using the docket modification timestamp and document count.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/regulations/docket" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"docket_id": "EPA-HQ-OAR-2024-0358"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `docket_id` | string | No | Regulations.gov docket id, e.g. `EPA-HQ-OAR-2024-0358`. Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]{1,79}$. |
| `url` | string | No | A pasted https://www.regulations.gov/docket/{docketId} URL; alternative to `docket_id`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "abstract": "Following the March 8, 2024, publication of the final rule titled “Standards of Performance for New, Reconstructed, and Modified Sources and Emissions Guidel...",
  "agency_id": "EPA",
  "comments_posted_count": 21,
  "comments_received_count": 26,
  "docket_id": "EPA-HQ-OAR-2024-0358",
  "docket_type": "Rulemaking",
  "document_count": 98,
  "effective_date": null,
  "keywords": null,
  "location": "HQ-OAR",
  "modify_date": "2026-11-10T21:08:38Z",
  "object_id": "0b00006486600434",
  "observed_at_ms": 1798476740377,
  "program": null,
  "rin": null,
  "title": "Reconsideration of Oil and Natural Gas Sector Climate Review Final Rule",
  "url": "https://www.regulations.gov/docket/EPA-HQ-OAR-2024-0358"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `docket_id` | The standard Regulations.gov identifier string assigned to the docket. |
| `title` | The formal title describing the regulatory proceeding or subject matter. |
| `abstract` | A narrative summary explaining the scope, purpose, or history of the docket. |
| `agency_id` | The acronym or short code of the federal agency administering the docket, such as EPA. |
| `docket_type` | The procedural category of the docket, such as Rulemaking or Nonrulemaking. |
| `document_count` | The total number of agency-issued notices, rules, and supporting documents filed within the docket. |
| `comments_posted_count` | The total number of public submissions that have been reviewed and published on the docket. |
| `comments_received_count` | The total number of comment submissions received by the agency, including those not yet or never posted publicly. |
| `modify_date` | An ISO 8601 UTC timestamp indicating when the docket record was last modified. |

### Notes

- Requests accept either a `docket_id` matching `^[A-Za-z0-9][A-Za-z0-9_.-]{1,79}$` or a full Regulations.gov docket URL via `url`.
- If Regulations.gov does not recognize the supplied docket ID, the endpoint returns a `not_found` error rather than an empty object or zero counts.
- To find docket IDs across agencies or topics, use [regulations/dockets](dockets.md); to fetch specific filings inside a docket, use [regulations/document](document.md).
- Data comes from Regulations.gov and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/regulations/docket.json`](../../../catalog/models/regulations/docket.json) · Store page: https://www.sandbase.ai/model/regulations/docket
