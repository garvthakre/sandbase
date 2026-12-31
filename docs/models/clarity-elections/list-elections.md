# Clarity Elections Event Directory API: pricing, parameters and code examples

`clarity-elections/list-elections` · data API · Clarity Elections · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/clarity-elections.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=clarity-elections%2Flist-elections#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List past and current elections published on Clarity ENR portals by state, county, or results URL to retrieve election IDs and event dates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=clarity-elections%2Flist-elections#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=clarity-elections%2Flist-elections#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "clarity-elections/list-elections", "county": "Cumberland", "state": "NJ"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('clarity-elections/list-elections', {'county': 'Cumberland', 'state': 'NJ'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("clarity-elections/list-elections", {
  "county": "Cumberland",
  "state": "NJ"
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
	result, err := c.Run(ctx, "clarity-elections/list-elections", sandbase.Params{
		"county": "Cumberland",
		"state": "NJ",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/clarity-elections/list-elections` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted results.enr.clarityelections.com URL such as https://results.enr.clarityelections.com/NJ/Cumberland/127562/web.345435/#/summary; state, county and election id are read from its path. Takes precedence over…  |
| `state` | string |  | Two-letter US state code of the Clarity site, e.g. IA (a state site) or NJ with county Cumberland (a county site). Case-insensitive. Pattern: ^[A-Za-z]{2}$.  |
| `county` | string |  | County path segment exactly as the site writes it after the state (case-sensitive), e.g. Cumberland, Black_Hawk; spaces become underscores. Omit for a state-level site.  |

## Details

This API retrieves a list of all elections published on a specific Clarity Election Night Reporting (ENR) site, sorted newest first. It requires either a two-letter state code (with an optional county name for local jurisdictions) or a direct Clarity results URL.

### Use cases

- Look up the election ID for a specific jurisdiction before fetching vote totals with get-results.
- Check whether a state or county reports its election data through a Clarity ENR portal.
- Enumerate past election events and dates for a specific county to build an archive.
- Resolve a pasted Clarity results webpage URL into its underlying structured IDs and metadata.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/clarity-elections/list-elections" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"county": "Cumberland", "state": "NJ"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `county` | string | No | County path segment exactly as the site writes it after the state (case-sensitive), e.g. Cumberland, Black_Hawk; spaces become underscores. Omit for a state-level site. |
| `state` | string | No | Two-letter US state code of the Clarity site, e.g. IA (a state site) or NJ with county Cumberland (a county site). Case-insensitive. Pattern: ^[A-Za-z]{2}$. |
| `url` | string | No | A pasted results.enr.clarityelections.com URL such as https://results.enr.clarityelections.com/NJ/Cumberland/127562/web.345435/#/summary; state, county and election id are read from its path. Takes precedence over state and county. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "county": "Cumberland",
  "elections": [
    {
      "county": "Cumberland",
      "date": "2026-11-03",
      "election_id": "127562",
      "name": "2026 GENERAL ELECTION",
      "results_url": "https://results.enr.clarityelections.com/NJ/Cumberland/127562/",
      "state": "NJ"
    }
  ],
  "observed_at_ms": 1797262191828,
  "site_level": "county",
  "source_url": "https://results.enr.clarityelections.com/NJ/Cumberland/elections.json",
  "state": "NJ"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of elections listed for the specified jurisdiction. |
| `county` | The county name matching the site segment, or null for state-level portals. |
| `state` | Two-letter US state code of the election portal. |
| `site_level` | Jurisdiction level of the Clarity portal, such as 'county' or 'state'. |
| `source_url` | Direct URL to the remote elections.json file on Clarity's server. |
| `observed_at_ms` | Unix timestamp in milliseconds when the election data was fetched. |
| `elections[].election_id` | Unique numeric string identifying the specific election on Clarity ENR. |
| `elections[].name` | Official title of the election as published on the portal. |
| `elections[].date` | Date of the election formatted as YYYY-MM-DD. |
| `elections[].results_url` | Base web URL hosting the public results for this election. |

### Notes

- County names must match the URL path segment exactly, replacing spaces with underscores (e.g., Black_Hawk).
- Providing a full Clarity URL via the `url` parameter overrides any values passed into `state` and `county`.
- To retrieve race outcomes and vote counts using an ID found here, call [clarity-elections/get-results](get-results.md).
- Data comes from Clarity Elections and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/clarity-elections/list-elections.json`](../../../catalog/models/clarity-elections/list-elections.json) · Store page: https://www.sandbase.ai/model/clarity-elections/list-elections
