# DoD SBIR/STTR topics Get Release Schedule API: pricing, parameters and code examples

`dodsbirsttr-mil/get-release-schedule` · data API · DoD SBIR/STTR topics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dod-sbir-sttr-topics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dodsbirsttr-mil%2Fget-release-schedule#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answer when the next topics will be released or close, independent of a specific solicitation.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dodsbirsttr-mil%2Fget-release-schedule#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dodsbirsttr-mil%2Fget-release-schedule#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dodsbirsttr-mil/get-release-schedule"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dodsbirsttr-mil/get-release-schedule', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dodsbirsttr-mil/get-release-schedule", {});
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
	result, err := c.Run(ctx, "dodsbirsttr-mil/get-release-schedule", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dodsbirsttr-mil/get-release-schedule` with the body above minus `model`.

## Details

This API returns the planned pre-release, opening, and closing dates for Department of Defense SBIR and STTR topic releases for the current and upcoming fiscal years. It requires no request parameters or request body.

### Use cases

- Identify upcoming topic pre-release dates to prepare research proposals in advance.
- Track proposal submission deadlines across the active fiscal year.
- Forecast federal funding schedules to align internal R&D milestones with release windows.
- Retrieve the active DoD fiscal year number programmatically.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dodsbirsttr-mil/get-release-schedule" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "current": [
    {
      "close_date": "2026-11-25T17:00:00Z",
      "fiscal_year": 2027,
      "open_date": "2026-10-28T12:00:00Z",
      "pre_release_date": "2026-10-07T12:00:00Z",
      "schedule_id": "ba493c53f9be4862b53a847f2b1d8d51_44",
      "title": "SBIR/STTR Release 1"
    }
  ],
  "current_fiscal_year": 2027,
  "next": [],
  "observed_at_ms": 1798473519194,
  "source_url": "https://www.dodsbirsttr.mil/submissions/api/public/solicitation-schedule/getCurrentNextFiscal"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `current[]` | List of scheduled solicitation releases for the current fiscal year. |
| `current[].schedule_id` | Unique alphanumeric identifier for the scheduled release. |
| `current[].title` | Display title of the solicitation release. |
| `current[].fiscal_year` | Four-digit fiscal year for the release. |
| `current[].pre_release_date` | ISO 8601 UTC timestamp when topics are published for public review prior to open submission. |
| `current[].open_date` | ISO 8601 UTC timestamp when proposal submissions officially open. |
| `current[].close_date` | ISO 8601 UTC timestamp for the final proposal submission deadline. |
| `current_fiscal_year` | Current fiscal year number represented as an integer. |
| `observed_at_ms` | Epoch timestamp in milliseconds recording when the schedule was retrieved. |

### Notes

- All release deadlines and opening times are provided as ISO 8601 UTC timestamps.
- The `next` array may be empty if the schedule for the subsequent fiscal year has not yet been determined.
- To view active or past solicitations associated with these cycles, use [dodsbirsttr-mil/list-solicitations](list-solicitations.md) or find published topics via [dodsbirsttr-mil/search-topics](search-topics.md).
- Data comes from DoD SBIR/STTR topics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dodsbirsttr-mil/get-release-schedule.json`](../../../catalog/models/dodsbirsttr-mil/get-release-schedule.json) · Store page: https://www.sandbase.ai/model/dodsbirsttr-mil/get-release-schedule
