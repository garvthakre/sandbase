# Federal Reserve Board Calendar API: pricing, parameters and code examples

`federalreserve/calendar` · data API · Federal Reserve Board · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-reserve-board.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=federalreserve%2Fcalendar#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

See what the Federal Reserve Board has scheduled (or held) in a given month: upcoming speeches, the next FOMC meeting, release dates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=federalreserve%2Fcalendar#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=federalreserve%2Fcalendar#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "federalreserve/calendar", "month": "2026-09"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('federalreserve/calendar', {'month': '2026-09'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("federalreserve/calendar", {
  "month": "2026-09"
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
	result, err := c.Run(ctx, "federalreserve/calendar", sandbase.Params{
		"month": "2026-09",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/federalreserve/calendar` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string |  | Event type as the site's checkboxes name it.  |
| `month` | string | yes | Calendar month, YYYY-MM. Pattern: ^[0-9]{4}-[0-9]{2}$.  |

## Details

The Federal Reserve Board Calendar API returns scheduled and historical events for a single month, including FOMC meetings, governor speeches, testimony, statistical release dates, and federal holidays. Requests require a month formatted as YYYY-MM and can optionally be filtered by event type.

### Use cases

- Tracking upcoming Federal Open Market Committee (FOMC) meeting dates and press conferences.
- Alerting trading desks to publication times for regular statistical releases like commercial paper and exchange rates.
- Monitoring scheduled public speeches and congressional testimony by Federal Reserve Board governors.
- Checking Federal Reserve holiday observances and board meeting dates for operational planning.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/federalreserve/calendar" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"month": "2026-09"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `month` | string | Yes | Calendar month, YYYY-MM. Pattern: ^[0-9]{4}-[0-9]{2}$. |
| `type` | string | No | Event type as the site's checkboxes name it. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "coverage_first_month": "2017-01",
  "coverage_last_month": "2027-12",
  "events": [
    {
      "days": "1",
      "description": "Economic Outlook and Financial Inclusion",
      "link": null,
      "live_url": "https://jpmchase.zoom.us/j/95033879625",
      "location": "At the Second Chance Lending Forum, hosted by Prosperity Now and the Collateral Consequences Resource Center, Washington D.C.",
      "time": "9:05 a.m.",
      "title": "Speech - Governor Michael S. Barr",
      "type": "Speeches"
    }
  ],
  "month": "2026-09",
  "observed_at_ms": 1798474860603,
  "source_url": "https://www.federalreserve.gov/json/calendar.json",
  "type": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `coverage_first_month` | The earliest calendar month available in the dataset, formatted as YYYY-MM. |
| `coverage_last_month` | The latest calendar month available in the dataset, formatted as YYYY-MM. |
| `events[].days` | A comma-separated string of day numbers within the month on which the event takes place. |
| `events[].title` | The title or subject identifier of the event, such as a speech topic or release series code. |
| `events[].type` | The category classification of the event, such as 'Speeches' or 'Stat'. |
| `events[].time` | The scheduled time of day for the event, typically expressed in U.S. Eastern time with a.m. or p.m. |
| `events[].location` | The venue or hosting organization of the event, or null if not applicable. |
| `events[].live_url` | Direct URL to a live video stream or webinar for the event, or null if unavailable. |
| `observed_at_ms` | Unix timestamp in milliseconds when this calendar snapshot was recorded. |

### Notes

- The `month` parameter must match the pattern `^[0-9]{4}-[0-9]{2}$`. Querying a month outside the range defined by `coverage_first_month` and `coverage_last_month` returns an empty `events` list.
- Events spanning multiple dates display all active days as a comma-separated list in `events[].days` rather than as separate objects.
- To access full texts or dedicated meeting records, see [federalreserve/speeches](speeches.md) and [federalreserve/fomc-meetings](fomc-meetings.md).
- Data comes from Federal Reserve Board and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/federalreserve/calendar.json`](../../../catalog/models/federalreserve/calendar.json) · Store page: https://www.sandbase.ai/model/federalreserve/calendar
