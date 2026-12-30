# New Hampshire Secretary of Race Results API: pricing, parameters and code examples

`sos-nh/race-results` · data API · New Hampshire Secretary of · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/new-hampshire-secretary-of.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sos-nh%2Frace-results#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

NH vote counts and winners for a specific race.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sos-nh%2Frace-results#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sos-nh%2Frace-results#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sos-nh/race-results", "office": "governor"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sos-nh/race-results', {'office': 'governor'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sos-nh/race-results", {
  "office": "governor"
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
	result, err := c.Run(ctx, "sos-nh/race-results", sandbase.Params{
		"office": "governor",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sos-nh/race-results` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Even state election year, 2016 to 2026. Defaults to 2026.  |
| `party` | string |  | Party primary; required for state_primary results.  |
| `county` | string |  | NH county for its town and ward file, e.g. Hillsborough. Omit for the statewide summary.  |
| `office` | string | yes | Office or race, e.g. governor, US senator, representative in congress district 1, executive council district 2, state senate district 9, state representatives hillsborough, county offices belknap.  |
| `election` | string |  | general (November) or state_primary (September). Defaults to general.  |
| `include_areas` | boolean |  | Include per county or town rows. Defaults to true.  |

## Details

This API returns official New Hampshire election results for a specified office, covering general elections and state primaries from 2016 through 2026. It outputs candidate vote totals, parties, identified race leaders, and per-county or per-town vote breakdowns. Requests require an office name, along with optional parameters to specify the election year, election type, party, or county.

### Use cases

- Retrieve statewide vote totals and winners for the New Hampshire gubernatorial race.
- Pull town-by-town vote breakdowns for a specific county by providing the county name.
- Check whether recount numbers or election-night figures have been certified for a contest.
- Collect historical general and state primary tallies for legislative and congressional districts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sos-nh/race-results" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"office": "governor"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `county` | string | No | NH county for its town and ward file, e.g. Hillsborough. Omit for the statewide summary. |
| `election` | string | No | general (November) or state_primary (September). Defaults to general. |
| `include_areas` | boolean | No | Include per county or town rows. Defaults to true. |
| `office` | string | Yes | Office or race, e.g. governor, US senator, representative in congress district 1, executive council district 2, state senate district 9, state representatives hillsborough, county offices belknap. |
| `party` | string | No | Party primary; required for state_primary results. |
| `year` | number | No | Even state election year, 2016 to 2026. Defaults to 2026. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "contests": [
    {
      "areas": [
        {
          "name": "Belknap",
          "votes": [
            11152
          ],
          "write_ins": 46
        }
      ],
      "candidate_order": [
        "Cinde Warmington"
      ],
      "candidates": [
        {
          "name": "Kelly Ayotte",
          "party": "r",
          "party_name": "Republican",
          "votes": 324734,
          "write_in": false
        }
      ],
      "leaders": [
        "Kelly Ayotte"
      ],
      "name": "Governor",
      "seats": 1,
      "total_votes": 632943,
      "write_ins": 745
    }
  ],
  "date": "2026-11-03",
  "election": "general",
  "file": {
    "format": "xlsx",
    "group": "Governor",
    "label": "Governor Summnary",
    "url": "https://www.sos.nh.gov/sites/g/files/ehbemt561/files/media/media_document/2026-ge-governor-summary.xlsx"
  },
  "listing_url": "https://www.sos.nh.gov/2026-general-election-results",
  "note": "Official NH Secretary of State tallies as reported by town and city clerks; subject to amendments and recounts.",
  "observed_at_ms": 1798473759999,
  "party": null,
  "title": "Governor",
  "year": 2026
}
```

### Response fields

| Field | Meaning |
|---|---|
| `contests[]` | List of election contests returned for the queried office. |
| `contests[].areas[]` | Geographic breakdown of results by county or town, detailing individual vote counts and write-ins. |
| `contests[].candidate_order[]` | List of candidate names matching the index positions of vote counts inside each area's votes array. |
| `contests[].candidates[].name` | Full name of the running candidate. |
| `contests[].candidates[].votes` | Total certified votes received by the candidate across the entire contest. |
| `contests[].leaders[]` | List of candidate names currently leading or declared winners of the contest. |
| `contests[].total_votes` | Total number of votes cast across all candidates and write-ins for the contest. |
| `file` | Metadata detailing the source Excel workbook published by the Secretary of State, including file URL and format. |
| `listing_url` | Direct URL to the official Secretary of State web page hosting the election results. |
| `observed_at_ms` | Timestamp in Unix milliseconds indicating when the result data was recorded. |

### Notes

- When querying `state_primary` elections, the `party` parameter is required.
- Provide a `county` name to receive local town and ward figures; omitting it returns the statewide summary with county-level areas.
- Before clerks report or post results for an election, the API returns a `not_found` status with a 'not posted yet' message.
- To find available contests or verify election dates, refer to [sos-nh/election-results-index](election-results-index.md) and [sos-nh/election-calendar](election-calendar.md).
- Data comes from New Hampshire Secretary of and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sos-nh/race-results.json`](../../../catalog/models/sos-nh/race-results.json) · Store page: https://www.sandbase.ai/model/sos-nh/race-results
