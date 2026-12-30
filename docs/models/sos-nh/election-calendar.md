# New Hampshire Secretary of Election Calendar API: pricing, parameters and code examples

`sos-nh/election-calendar` · data API · New Hampshire Secretary of · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/new-hampshire-secretary-of.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sos-nh%2Felection-calendar#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When is the NH primary, general or town election; dates and deadlines for New Hampshire elections and candidates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sos-nh%2Felection-calendar#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sos-nh%2Felection-calendar#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sos-nh/election-calendar"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sos-nh/election-calendar', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sos-nh/election-calendar", {});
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
	result, err := c.Run(ctx, "sos-nh/election-calendar", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sos-nh/election-calendar` with the body above minus `model`.

## Details

This API returns the official New Hampshire election calendar published by the NH Secretary of State, including dates for state primaries, general elections, and local town elections. It also provides links to full official calendar documents containing campaign and filing deadlines. The endpoint requires no request parameters.

### Use cases

- Determining upcoming dates for New Hampshire state primaries, general elections, and town elections.
- Accessing official PDF calendars containing campaign finance and candidate filing deadlines.
- Powering automated election date reminders and voter registration count-downs for New Hampshire voters.
- Integrating state election milestones into civic calendar applications and news dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sos-nh/election-calendar" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "documents": [
    {
      "format": "pdf",
      "title": "Full Election Calendar",
      "url": "https://www.sos.nh.gov/sites/g/files/ehbemt561/files/inline-documents/sonh/political-calendar-2026-2027-tops-pages-of-calendar-landscape_0.pdf"
    }
  ],
  "elections": [
    {
      "date": "2026-03-10",
      "date_text": "March 10, 2026",
      "name": "TOWN ELECTION"
    }
  ],
  "observed_at_ms": 1798473757846,
  "source_url": "https://www.sos.nh.gov/elections/2026-2027-political-calendar",
  "title": "2026-2027 Political Calendar"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The title of the active political calendar period. |
| `source_url` | The official New Hampshire Secretary of State URL from which the calendar was retrieved. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the calendar data was captured. |
| `elections[]` | List of scheduled New Hampshire election events. |
| `elections[].date` | The election date in ISO 8601 format (YYYY-MM-DD). |
| `elections[].date_text` | Human-readable text representation of the election date. |
| `elections[].name` | The official name or type of the election event. |
| `documents[]` | List of supplemental calendar documents detailing deadlines and legal milestones. |
| `documents[].format` | The file format of the linked document, such as "pdf". |
| `documents[].url` | The direct URL to download the full election calendar document. |

### Notes

- The endpoint takes no query parameters or request body and returns the complete active calendar.
- Election dates are provided in both machine-parseable ISO 8601 (YYYY-MM-DD) format and localized display text.
- To access official candidate filings and related statewide election files, refer to [sos-nh/election-documents](election-documents.md).
- Data comes from New Hampshire Secretary of and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sos-nh/election-calendar.json`](../../../catalog/models/sos-nh/election-calendar.json) · Store page: https://www.sandbase.ai/model/sos-nh/election-calendar
