# New Hampshire Secretary of Election Results Index API: pricing, parameters and code examples

`sos-nh/election-results-index` · data API · New Hampshire Secretary of · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/new-hampshire-secretary-of.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sos-nh%2Felection-results-index#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find links to New Hampshire election result workbooks, voter checklists, and publication status flags by election type, year, and political party.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sos-nh%2Felection-results-index#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sos-nh%2Felection-results-index#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sos-nh/election-results-index"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sos-nh/election-results-index', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sos-nh/election-results-index", {});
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
	result, err := c.Run(ctx, "sos-nh/election-results-index", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sos-nh/election-results-index` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Even state election year, 2016 to 2026. Defaults to 2026.  |
| `party` | string |  | Party primary; required for state_primary results.  |
| `election` | string |  | general (November) or state_primary (September). Defaults to general.  |

## Details

This API returns an index of official election result workbooks and documents published by the New Hampshire Secretary of State for general and state primary elections. It accepts a year, election type, and optional political party, returning links to files for all state, congressional, and county offices alongside publication status flags. You can inspect available files for voter turnout checklists or retrieve specific race labels.

### Use cases

- Check whether specific race result spreadsheets have been published on election night.
- Retrieve the direct download URLs for official ballots cast and voter checklist workbooks.
- Find exact race office labels to query detailed breakdown data in [sos-nh/race-results](race-results.md).
- Track the count of published election files across different election years.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sos-nh/election-results-index" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `election` | string | No | general (November) or state_primary (September). Defaults to general. |
| `party` | string | No | Party primary; required for state_primary results. |
| `year` | number | No | Even state election year, 2016 to 2026. Defaults to 2026. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "election": "general",
  "files": [
    {
      "format": "xlsx",
      "group": null,
      "label": "Ballots Cast",
      "posted": true,
      "url": "https://www.sos.nh.gov/sites/g/files/ehbemt561/files/media/media_document/2026-ge-ballots-cast.xlsx"
    }
  ],
  "intro": "2026 General Election Results",
  "observed_at_ms": 1798473757887,
  "pages": [],
  "party": null,
  "posted_count": 77,
  "source_url": "https://www.sos.nh.gov/2026-general-election-results",
  "title": "2026 General Election Results",
  "year": 2026
}
```

### Response fields

| Field | Meaning |
|---|---|
| `election` | The election type queried, such as 'general' or 'state_primary'. |
| `year` | The even calendar year of the election as an integer. |
| `party` | The political party queried for a state primary election, or null for general elections. |
| `posted_count` | Total count of result files that have been posted online for this election. |
| `observed_at_ms` | Timestamp in milliseconds since Unix epoch indicating when the index was last checked. |
| `source_url` | Direct URL to the New Hampshire Secretary of State web page where these results are posted. |
| `files[].label` | The descriptive name of the race, office, or turnout report. |
| `files[].group` | The category or office grouping for the file, or null for general administrative files. |
| `files[].format` | The file extension and document format, such as 'xlsx'. |
| `files[].posted` | Boolean flag indicating whether the results workbook has been published online. |

### Notes

- Supported years are even election years from 2016 to 2026; omitting the parameter defaults to 2026.
- The 'party' parameter is required when 'election' is set to 'state_primary', but should be omitted or null for general elections.
- To parse the data inside individual files, pass the matching office label to [sos-nh/race-results](race-results.md).
- Data comes from New Hampshire Secretary of and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sos-nh/election-results-index.json`](../../../catalog/models/sos-nh/election-results-index.json) · Store page: https://www.sandbase.ai/model/sos-nh/election-results-index
