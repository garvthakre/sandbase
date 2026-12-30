# FAA public records N Number Availability API: pricing, parameters and code examples

`faa/n-number-availability` · data API · FAA public records · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/faa-public-records.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=faa%2Fn-number-availability#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pick a tail number for a new registration or reservation, or check which numbers in a vanity pattern are free.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=faa%2Fn-number-availability#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=faa%2Fn-number-availability#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "faa/n-number-availability", "end": 699, "start": 600}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('faa/n-number-availability', {'end': 699, 'start': 600})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("faa/n-number-availability", {
  "end": 699,
  "start": 600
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
	result, err := c.Run(ctx, "faa/n-number-availability", sandbase.Params{
		"end": 699,
		"start": 600,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/faa/n-number-availability` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `end` | number | yes | Last number of the range (inclusive). Digits + suffix letters must fit in 5 characters.  |
| `page` | number |  | Page.  |
| `start` | number | yes | First number of the range.  |
| `suffix` | string |  | 0-2 trailing letters (no I or O), e.g. JB. Omit for all-numeric N-numbers.  |

## Details

This API returns unassigned and unreserved US aircraft N-numbers within a specified numeric range. It requires a starting number, an ending number, and accepts an optional one- or two-letter suffix along with a page number. Results reflect tail numbers available as of the FAA registry's most recent nightly update.

### Use cases

- Select an available tail number when registering a newly acquired aircraft.
- Check for open registration numbers containing specific vanity initials or corporate codes.
- Identify available sequential blocks of numbers for fleet aircraft registrations.
- Screen candidate tail numbers prior to paying for an FAA N-number reservation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/faa/n-number-availability" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"end": 699, "start": 600, "suffix": "JB"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `end` | number | Yes | Last number of the range (inclusive). Digits + suffix letters must fit in 5 characters. |
| `page` | number | No | Page. |
| `start` | number | Yes | First number of the range. |
| `suffix` | string | No | 0-2 trailing letters (no I or O), e.g. JB. Omit for all-numeric N-numbers. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "available": [
    "N628JB"
  ],
  "count": 13,
  "end": "699",
  "observed_at_ms": 1798442745129,
  "page": 1,
  "pages": 1,
  "range": "N600JB to N699JB",
  "showing_from": 1,
  "showing_to": 13,
  "source_url": "https://registry.faa.gov/AircraftInquiry/Search/NNumberAvailabilityResult?Characterstxt=JB&Starttxt=600&Endingtxt=699&Page=1",
  "start": "600",
  "suffix": "JB",
  "total": 13
}
```

### Response fields

| Field | Meaning |
|---|---|
| `available[]` | An available, unreserved FAA registration mark including the 'N' prefix. |
| `count` | Number of available N-numbers returned on the current page. |
| `total` | Total count of available N-numbers found across all pages for the requested range. |
| `page` | Current page number of the search results. |
| `pages` | Total number of pages available for the given query. |
| `range` | String describing the queried start and end boundaries of the N-number search. |
| `observed_at_ms` | Timestamp of the query observation represented as milliseconds since the Unix epoch. |
| `source_url` | The official FAA registry URL corresponding to the submitted search query. |

### Notes

- The total length of the numeric digits and suffix characters must not exceed 5 characters.
- The `suffix` parameter accepts up to two letters, but excludes the letters 'I' and 'O' per FAA standards.
- Results are paginated with a maximum of 50 available tail numbers per page.
- Availability reflects the registry's nightly snapshot; confirm individual numbers with [faa/aircraft](aircraft.md) before filing registration requests.
- Data comes from FAA public records and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/faa/n-number-availability.json`](../../../catalog/models/faa/n-number-availability.json) · Store page: https://www.sandbase.ai/model/faa/n-number-availability
