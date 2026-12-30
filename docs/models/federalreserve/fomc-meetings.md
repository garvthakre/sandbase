# Federal Reserve Board Fomc Meetings API: pricing, parameters and code examples

`federalreserve/fomc-meetings` · data API · Federal Reserve Board · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-reserve-board.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=federalreserve%2Ffomc-meetings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find FOMC meeting dates and the statement, minutes or projections documents for a meeting; pass a statement URL's slug to `press_release`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=federalreserve%2Ffomc-meetings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=federalreserve%2Ffomc-meetings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "federalreserve/fomc-meetings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('federalreserve/fomc-meetings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("federalreserve/fomc-meetings", {});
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
	result, err := c.Run(ctx, "federalreserve/fomc-meetings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/federalreserve/fomc-meetings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Restrict to one year; omit for every year on the page.  |

## Details

Returns Federal Open Market Committee (FOMC) meeting dates alongside links to official statements, implementation notes, minutes, press conferences, and economic projections. It accepts an optional year parameter to isolate a single calendar year or returns all available years when omitted.

### Use cases

- Populate macroeconomic event calendars with scheduled and unscheduled FOMC meeting dates.
- Retrieve direct links to official FOMC post-meeting statements and their PDF versions.
- Track publication dates and URLs for FOMC meeting minutes and Summary of Economic Projections tables.
- Extract statement URLs to fetch full statement text through the federalreserve/press-release API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/federalreserve/fomc-meetings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `year` | number | No | Restrict to one year; omit for every year on the page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "meetings": [
    {
      "dates": "27-28",
      "implementation_note_url": "https://www.federalreserve.gov/newsevents/pressreleases/monetary20260128a1.htm",
      "meeting_date": "20260128",
      "minutes_pdf_url": "https://www.federalreserve.gov/monetarypolicy/files/fomcminutes20260128.pdf",
      "minutes_released": "February 18, 2026",
      "minutes_url": "https://www.federalreserve.gov/monetarypolicy/fomcminutes20260128.htm",
      "month": "January",
      "month_number": 1,
      "other_links": [
        {
          "text": "Statement on Longer-Run Goals and Monetary Policy Strategy",
          "url": "https://www.federalreserve.gov/newsevents/pressreleases/monetary20260128b.htm"
        }
      ],
      "press_conference_url": "https://www.federalreserve.gov/monetarypolicy/fomcpressconf20260128.htm",
      "projections_pdf_url": null,
      "projections_url": null,
      "statement_pdf_url": "https://www.federalreserve.gov/monetarypolicy/files/monetary20260128a1.pdf",
      "statement_url": "https://www.federalreserve.gov/newsevents/pressreleases/monetary20260128a.htm",
      "unscheduled": false,
      "year": 2026
    }
  ],
  "observed_at_ms": 1798474860586,
  "source_url": "https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm",
  "year": null,
  "years_available": [
    2021
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `meetings[].meeting_date` | The primary meeting conclusion date formatted as an eight-digit YYYYMMDD string. |
| `meetings[].dates` | The day range of the meeting as a string (such as "27-28"), appending an asterisk when accompanied by a Summary of Economic Projections. |
| `meetings[].statement_url` | Direct URL to the HTML version of the post-meeting policy statement, or null if not yet released. |
| `meetings[].minutes_released` | Human-readable publication date of the meeting minutes, formatted as Month DD, YYYY. |
| `meetings[].projections_url` | Direct URL to the HTML Summary of Economic Projections, or null for meetings without projections. |
| `meetings[].unscheduled` | Boolean indicating whether the meeting took place outside the regularly published annual calendar. |
| `meetings[].other_links[].url` | Direct URL to ancillary meeting documentation, such as the Statement on Longer-Run Goals. |
| `years_available[]` | Integer list of all calendar years currently supported and published on the Federal Reserve calendar page. |

### Notes

- Requesting a year not included in the years covered by the source calendar returns a not_found error.
- Future meetings contain scheduled dates but leave document links like statement_url and minutes_url as null until published.
- Statement URLs can be passed into [federalreserve/press-release](press-release.md) to extract the full release text.
- Data comes from Federal Reserve Board and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/federalreserve/fomc-meetings.json`](../../../catalog/models/federalreserve/fomc-meetings.json) · Store page: https://www.sandbase.ai/model/federalreserve/fomc-meetings
