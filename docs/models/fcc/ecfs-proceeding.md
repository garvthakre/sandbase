# FCC ECFS Proceeding API: pricing, parameters and code examples

`fcc/ecfs-proceeding` · data API · FCC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fcc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fcc%2Fecfs-proceeding#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a docket number and want its title, bureau, comment deadlines and how many filings it holds.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fcc%2Fecfs-proceeding#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fcc%2Fecfs-proceeding#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fcc/ecfs-proceeding", "docket": "17-108"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fcc/ecfs-proceeding', {'docket': '17-108'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fcc/ecfs-proceeding", {
  "docket": "17-108"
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
	result, err := c.Run(ctx, "fcc/ecfs-proceeding", sandbase.Params{
		"docket": "17-108",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fcc/ecfs-proceeding` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `docket` | string | yes | Docket name, e.g. `17-108`. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{1,19}$.  |

## Details

Returns summary face card metadata for a single FCC Electronic Comment Filing System (ECFS) proceeding. It accepts an FCC docket identifier and delivers docket details including bureau assignment, comment deadlines, status, and aggregate filing metrics.

### Use cases

- Verify public comment and reply comment deadlines for an active regulatory docket.
- Retrieve the managing FCC bureau and official title associated with a specific docket number.
- Track the volume of recent and lifetime submissions filed under a proceeding.
- Confirm whether a proceeding remains open or allows ex parte communications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fcc/ecfs-proceeding" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"docket": "17-108"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `docket` | string | Yes | Docket name, e.g. `17-108`. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{1,19}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bureau_code": "WC",
  "bureau_name": "Wireline Competition Bureau",
  "comment_end_date": "2020-03-30T00:00:00.000Z",
  "comment_reply_end_date": "2020-04-29T00:00:00.000Z",
  "comment_reply_start_date": "2017-04-26T14:49:35.900Z",
  "comment_start_date": "2017-04-26T14:49:35.900Z",
  "date_closed": "2099-12-31T23:59:59.999Z",
  "date_created": "2017-04-26T14:49:35.900Z",
  "date_last_modified": "2024-04-29T16:44:22.709Z",
  "description": "Restoring Internet Freedom",
  "exparte_allowed": true,
  "name": "17-108",
  "observed_at_ms": 1798473587835,
  "recent_filings": 1,
  "recent_filings_days": 30,
  "rulemaking_or_docket": "D",
  "status": null,
  "sunshine_end_date": "2017-12-14T04:59:59.000Z",
  "sunshine_start_date": "2024-04-19T04:00:00.000Z",
  "total_disseminated": 23982093,
  "total_filings": 23982105,
  "url": "https://www.fcc.gov/ecfs/search/search-filings/results?q=(proceedings.name:(%2217-108%22))"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The unique identifier or name of the docket, such as 17-108. |
| `description` | The official subject title or topic description of the proceeding. |
| `bureau_name` | The full name of the FCC bureau overseeing the docket, such as Wireline Competition Bureau. |
| `comment_end_date` | The closing deadline for public comments as an ISO 8601 UTC timestamp. |
| `comment_reply_end_date` | The closing deadline for reply comments as an ISO 8601 UTC timestamp. |
| `exparte_allowed` | A boolean indicating whether ex parte presentations are permitted in this proceeding. |
| `total_filings` | The total cumulative number of filings submitted under this docket. |
| `recent_filings` | The count of filings submitted within the window defined by recent_filings_days. |
| `url` | The web URL to view and search filings for this proceeding on the FCC ECFS portal. |

### Notes

- The docket parameter must match the pattern ^[A-Za-z0-9][A-Za-z0-9-]{1,19}$ (for example, 17-108).
- Invalid or unrecognized docket identifiers return a not_found status with an empty response body.
- To query or inspect individual submissions within a docket, use [fcc/ecfs-filings](ecfs-filings.md) or [fcc/ecfs-filing](ecfs-filing.md).
- Data comes from FCC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fcc/ecfs-proceeding.json`](../../../catalog/models/fcc/ecfs-proceeding.json) · Store page: https://www.sandbase.ai/model/fcc/ecfs-proceeding
