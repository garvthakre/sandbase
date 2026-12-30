# HUD FHA Approved Condominiums search Get Condo Comments API: pricing, parameters and code examples

`entp-hud/get-condo-comments` · data API · HUD FHA Approved Condominiums search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hud-fha-approved-condominiums-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=entp-hud%2Fget-condo-comments#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A search_condos row has has_comments true (or you want to check), and you need the comment text for a condo_id / submission.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=entp-hud%2Fget-condo-comments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=entp-hud%2Fget-condo-comments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "entp-hud/get-condo-comments", "condo_id": "A014977"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('entp-hud/get-condo-comments', {'condo_id': 'A014977'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("entp-hud/get-condo-comments", {
  "condo_id": "A014977"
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
	result, err := c.Run(ctx, "entp-hud/get-condo-comments", sandbase.Params{
		"condo_id": "A014977",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/entp-hud/get-condo-comments` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `condo_id` | string | yes | 7-character FHA condo project id (e.g. A014977), or a pasted condoshare.cfm / f17condo-maint.cfm URL carrying condo_id= or key=.  |
| `submission` | string |  | Submission (phase) number, zero-padded to 3 digits (default 001). Pattern: ^[0-9]{1,3}$.  |

## Details

Retrieves the public sharable comments recorded by HUD for a specific FHA-approved condominium project phase. It requires a 7-character FHA condominium project ID and accepts an optional submission phase number. Unknown project IDs return a not-found error, while projects without notes return an empty comment list.

### Use cases

- Checking deficiency notices such as missing insurance or financial statements noted by HUD reviewers.
- Fetching full comment text after encountering a positive comment flag in [entp-hud/search-condos](search-condos.md).
- Auditing previous approval feedback before submitting a condominium project recertification.
- Reviewing lender-relevant underwriting notes on specific phases of an FHA-approved development.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/entp-hud/get-condo-comments" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"condo_id": "A014977"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `condo_id` | string | Yes | 7-character FHA condo project id (e.g. A014977), or a pasted condoshare.cfm / f17condo-maint.cfm URL carrying condo_id= or key=. |
| `submission` | string | No | Submission (phase) number, zero-padded to 3 digits (default 001). Pattern: ^[0-9]{1,3}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "comments": [
    "Insufficent insurance, missing financials. 03/14/2025..BMH"
  ],
  "condo_id": "A014977",
  "condo_name": "500 BRICKELL WEST",
  "detail_url": "https://entp.hud.gov/idapp/html/f17condo-maint.cfm?key=A014977&phase=001&mode=Q&came_from=oth",
  "has_comments": true,
  "observed_at_ms": 1798473187851,
  "source_url": "https://entp.hud.gov/idapp/html/condoshare.cfm?condo_id=A014977&condo_phase=001&condo_name=500+BRICKELL+WEST",
  "submission": "001"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `comments[]` | List of comment strings recorded by HUD for the project phase. |
| `condo_id` | Seven-character FHA condominium project identifier. |
| `condo_name` | Registered name of the condominium project. |
| `detail_url` | URL to the project's maintenance and query detail page on HUD. |
| `has_comments` | Boolean indicating whether any comments were found for the requested phase. |
| `observed_at_ms` | Unix timestamp in milliseconds when the comments were retrieved. |
| `source_url` | Direct URL to the HUD comment sharing page for this project. |
| `submission` | Three-digit zero-padded submission or phase number. |

### Notes

- The condo_id input accepts either a 7-character ID (such as A014977) or a pasted HUD URL containing a condo_id or key parameter.
- The submission parameter must be one to three digits and defaults to 001 when omitted.
- For complete project approval data and status fields, use [entp-hud/get-condo-project](get-condo-project.md).
- Data comes from HUD FHA Approved Condominiums search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/entp-hud/get-condo-comments.json`](../../../catalog/models/entp-hud/get-condo-comments.json) · Store page: https://www.sandbase.ai/model/entp-hud/get-condo-comments
