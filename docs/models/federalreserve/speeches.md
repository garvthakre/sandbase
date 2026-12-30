# Federal Reserve Board Speeches API: pricing, parameters and code examples

`federalreserve/speeches` · data API · Federal Reserve Board · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-reserve-board.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=federalreserve%2Fspeeches#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List recent policy speeches or testimony by a given official or in a date range and get the slug to pass to `speech`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=federalreserve%2Fspeeches#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=federalreserve%2Fspeeches#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "federalreserve/speeches"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('federalreserve/speeches', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("federalreserve/speeches", {});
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
	result, err := c.Run(ctx, "federalreserve/speeches", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/federalreserve/speeches` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to` | string |  | Latest date to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `from` | string |  | Earliest date to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `kind` | string |  | `speech` (default) or `testimony`.  |
| `limit` | number |  | Rows per page, 1-100 (default 25).  |
| `query` | string |  | Case-insensitive substring matched against the title (and, for speeches, speaker and location).  |
| `offset` | number |  | Rows to skip; pass the previous page's `next_offset` to continue.  |
| `speaker` | string |  | Case-insensitive substring of the speaker line as the site prints it, e.g. `Jefferson`, `Vice Chair`, `Warsh`.  |

## Details

This API returns a reverse-chronological index of speeches and congressional testimony delivered by Federal Reserve Board members and staff from 2017 to the present. It accepts optional filters for content type, speaker name, search text, and date ranges. The resulting identifiers can be used to look up full transcripts.

### Use cases

- Find the slug for a recent address by an official to fetch the full transcript with federalreserve/speech.
- Track all congressional testimony delivered by Board members within a specific calendar year.
- Locate speeches mentioning specific policy topics or banking regulations using text search.
- Identify recorded public remarks by filtering for events with available live stream or video recordings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/federalreserve/speeches" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `from` | string | No | Earliest date to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `kind` | string | No | `speech` (default) or `testimony`. |
| `limit` | number | No | Rows per page, 1-100 (default 25). |
| `offset` | number | No | Rows to skip; pass the previous page's `next_offset` to continue. |
| `query` | string | No | Case-insensitive substring matched against the title (and, for speeches, speaker and location). |
| `speaker` | string | No | Case-insensitive substring of the speaker line as the site prints it, e.g. `Jefferson`, `Vice Chair`, `Warsh`. |
| `to` | string | No | Latest date to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "date": "2026-12-18",
      "external": false,
      "has_video": false,
      "kind": "speech",
      "live_url": null,
      "location": "At the Policy Roundtable: A Discussion with Federal and State  Financial Regulators and Industry Leaders, Little Rock, Arkansas",
      "note": null,
      "slug": "bowman20261218a",
      "speaker": "Vice Chair for Supervision Michelle W. Bowman",
      "time": "11:00 AM",
      "title": "Opening Remarks",
      "url": "https://www.federalreserve.gov/newsevents/speech/bowman20261218a.htm"
    }
  ],
  "kind": "speech",
  "last_update": "December 18, 2026",
  "limit": 25,
  "next_offset": 25,
  "observed_at_ms": 1798474863199,
  "offset": 0,
  "source_url": "https://www.federalreserve.gov/json/ne-speeches.json",
  "speaker": null,
  "total_matches": 1365
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].date` | The date the speech or testimony took place, in YYYY-MM-DD format. |
| `items[].time` | The local time the address was scheduled or delivered, including AM/PM designation. |
| `items[].speaker` | The name and official title of the speaker as published by the Board. |
| `items[].title` | The published title or headline of the speech or testimony. |
| `items[].location` | The event venue, host organization, or delivery context. |
| `items[].slug` | The unique identifier for the address, used to retrieve full transcripts via [federalreserve/speech](speech.md). |
| `items[].has_video` | Boolean indicating whether a video recording of the appearance is available. |
| `items[].live_url` | The URL for the live stream broadcast, or null if no stream is linked. |
| `next_offset` | The offset integer to pass into the next request to retrieve the subsequent page of results. |
| `total_matches` | The total number of records matching the requested filter parameters. |

### Notes

- Date parameters `from` and `to` require strict `YYYY-MM-DD` formatting.
- Pagination uses `offset` and `limit` (max 100); pass `next_offset` into the subsequent query to page through results.
- The `slug` field from each item links directly to full text retrieval via [federalreserve/speech](speech.md).
- Data comes from Federal Reserve Board and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/federalreserve/speeches.json`](../../../catalog/models/federalreserve/speeches.json) · Store page: https://www.sandbase.ai/model/federalreserve/speeches
