# The Numbers Release Schedule API: pricing, parameters and code examples

`the-numbers/release-schedule` · data API · The Numbers · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/the-numbers.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=the-numbers%2Frelease-schedule#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

What opens in theaters this weekend or this month, or what was released in a given year.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=the-numbers%2Frelease-schedule#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=the-numbers%2Frelease-schedule#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "the-numbers/release-schedule"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('the-numbers/release-schedule', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("the-numbers/release-schedule", {});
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
	result, err := c.Run(ctx, "the-numbers/release-schedule", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/the-numbers/release-schedule` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Calendar year; omit for upcoming releases from today.  |
| `limit` | number |  | Rows to return, default 200; truncated says when more matched.  |
| `month` | number |  | Keep only releases in this month.  |

## Details

This API returns domestic theatrical movie release schedules, covering upcoming titles by default or historical releases for a specified year and optional month. Each entry provides release dates, film titles, distribution companies, release formats, and domestic box office totals to date. Requests accept optional filter parameters for year, month, and result limits.

### Use cases

- Tracking upcoming theatrical titles scheduled to open in theaters this month.
- Cataloging all domestic theatrical releases that occurred in a specific calendar year.
- Identifying whether an upcoming film is scheduled for a Wide, Limited, or IMAX release.
- Monitoring which studio or distributor is releasing upcoming film titles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/the-numbers/release-schedule" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Rows to return, default 200; truncated says when more matched. |
| `month` | number | No | Keep only releases in this month. |
| `year` | number | No | Calendar year; omit for upcoming releases from today. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 200,
  "entries": [
    {
      "distributor": "GKIDS",
      "domestic_box_office_to_date": null,
      "release_date": "2026-12-30",
      "release_type": "Limited",
      "slug": "Look-Back-(2026-Japan)",
      "title": "Look Back",
      "url": "https://www.the-numbers.com/movie/Look-Back-(2026-Japan)"
    }
  ],
  "month": null,
  "observed_at_ms": 1798475611413,
  "source_url": "https://www.the-numbers.com/movies/release-schedule",
  "title": "Movie Theatrical Release Schedule",
  "total": 345,
  "truncated": true,
  "year": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `entries[].title` | The theatrical title of the film. |
| `entries[].release_date` | The domestic theatrical release date formatted as YYYY-MM-DD. |
| `entries[].release_type` | The release classification, such as Wide, Limited, IMAX, re-release, or Canceled. |
| `entries[].distributor` | The company handling domestic theatrical distribution. |
| `entries[].domestic_box_office_to_date` | Cumulative domestic box office gross earnings, or null if unreleased or unrecorded. |
| `entries[].slug` | The unique identifier slug used to identify the movie on The Numbers. |
| `total` | The total number of release records that match the query parameters. |
| `truncated` | True if the total matching results exceed the requested limit. |

### Notes

- Omitting the year parameter returns upcoming releases starting from the current date.
- Results default to a limit of 200 items; check the truncated field to determine if more records matched your query.
- Use the movie slug from entries[].slug with [the-numbers/get-movie](get-movie.md) to retrieve comprehensive financial and production details for a specific title.
- Data comes from The Numbers and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/the-numbers/release-schedule.json`](../../../catalog/models/the-numbers/release-schedule.json) · Store page: https://www.sandbase.ai/model/the-numbers/release-schedule
