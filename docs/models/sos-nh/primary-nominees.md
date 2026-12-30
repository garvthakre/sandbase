# New Hampshire Secretary of Primary Nominees API: pricing, parameters and code examples

`sos-nh/primary-nominees` · data API · New Hampshire Secretary of · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/new-hampshire-secretary-of.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sos-nh%2Fprimary-nominees#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who won the NH Democratic or Republican primary / who is the party's nominee for an office on the New Hampshire general election ballot.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sos-nh%2Fprimary-nominees#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sos-nh%2Fprimary-nominees#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sos-nh/primary-nominees", "office": "governor"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sos-nh/primary-nominees', {'office': 'governor'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sos-nh/primary-nominees", {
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
	result, err := c.Run(ctx, "sos-nh/primary-nominees", sandbase.Params{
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

Same call via the path form: `POST /v1/api/sos-nh/primary-nominees` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Even state election year, 2016 to 2026. Defaults to 2026.  |
| `office` | string | yes | Office or race, e.g. governor, US senator, representative in congress district 1, executive council district 2, state senate district 9, state representatives hillsborough, county offices belknap.  |

## Details

This API returns official New Hampshire Democratic and Republican state primary winners and candidate vote counts for specific offices. It accepts an office name and an optional even election year from 2016 through 2026. The response provides candidate tallies, winning nominees, and links to source spreadsheets published by the NH Secretary of State.

### Use cases

- Identify which candidates won the primary to appear on the general election ballot for an office.
- Compare vote counts between primary contenders within a party.
- Retrieve source spreadsheet URLs published by the state for official primary certifications.
- Track party nominations across historical even-year state primaries back to 2016.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sos-nh/primary-nominees" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"office": "governor"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `office` | string | Yes | Office or race, e.g. governor, US senator, representative in congress district 1, executive council district 2, state senate district 9, state representatives hillsborough, county offices belknap. |
| `year` | number | No | Even state election year, 2016 to 2026. Defaults to 2026. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "note": "Nominee = top vote-getter(s) among the party's own candidates in the official primary tally; write-in votes for other parties' candidates are excluded. Recou...",
  "observed_at_ms": 1798473758561,
  "office": "governor",
  "primaries": [
    {
      "contests": [
        {
          "candidates": [
            {
              "name": "Cinde Warmington",
              "party": "d",
              "party_name": "Democratic",
              "votes": 126626,
              "write_in": false
            }
          ],
          "name": "Governor - Democratic",
          "nominees": [
            "Cinde Warmington"
          ],
          "seats": 1,
          "total_votes": 131431
        }
      ],
      "date": "2026-09-08",
      "file": {
        "format": "xlsx",
        "group": "Governor",
        "label": "Governor Summary",
        "url": "https://www.sos.nh.gov/sites/g/files/ehbemt561/files/inline-documents/sonh/2026-sp-governor-summary-democratic.xlsx"
      },
      "party": "democratic",
      "title": "Governor - Democratic"
    }
  ],
  "source_urls": [
    "https://www.sos.nh.gov/2026-democratic-state-primary"
  ],
  "year": 2026
}
```

### Response fields

| Field | Meaning |
|---|---|
| `office` | The office or contest name searched in the request, such as 'governor'. |
| `year` | The even state election year for the primary election. |
| `observed_at_ms` | Timestamp when the primary data was extracted, in Unix milliseconds. |
| `primaries[].party` | The political party holding the primary contest, such as 'democratic' or 'republican'. |
| `primaries[].date` | The date the primary election was held, formatted as YYYY-MM-DD. |
| `primaries[].contests[].candidates[].name` | The full name of the candidate listed on the primary ballot. |
| `primaries[].contests[].candidates[].votes` | The total number of votes received by the candidate in the primary. |
| `primaries[].contests[].nominees[]` | List of winning candidate names designated as official nominees for the general election. |
| `primaries[].contests[].total_votes` | The combined vote count cast across all candidates in the party contest. |
| `primaries[].file.url` | URL to download the official Secretary of State result file (such as an XLSX spreadsheet). |

### Notes

- The 'year' parameter only accepts even-numbered state election years between 2016 and 2026, defaulting to 2026 when omitted.
- Nominee status reflects the top vote-getters among official party candidates and excludes write-in votes cast for members of other parties.
- For detailed town-by-town vote breakdowns or general election outcomes, query [sos-nh/race-results](race-results.md).
- Data comes from New Hampshire Secretary of and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sos-nh/primary-nominees.json`](../../../catalog/models/sos-nh/primary-nominees.json) · Store page: https://www.sandbase.ai/model/sos-nh/primary-nominees
