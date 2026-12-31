# DoD SBIR/STTR topics Solicitation Cycles API: pricing, parameters and code examples

`dodsbirsttr-mil/list-solicitations` · data API · DoD SBIR/STTR topics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dod-sbir-sttr-topics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dodsbirsttr-mil%2Flist-solicitations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover cycle_names for search_topics or solicitation_cycle_ids for get_solicitation_releases.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dodsbirsttr-mil%2Flist-solicitations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dodsbirsttr-mil%2Flist-solicitations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dodsbirsttr-mil/list-solicitations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dodsbirsttr-mil/list-solicitations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dodsbirsttr-mil/list-solicitations", {});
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
	result, err := c.Run(ctx, "dodsbirsttr-mil/list-solicitations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dodsbirsttr-mil/list-solicitations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Keep only cycles of this program year.  |
| `status` | string |  | Which list to return; default active.  |
| `program` | string |  | Keep only this program.  |

## Details

This API returns active and archived Department of Defense (DoD) SBIR and STTR solicitation cycles from 1983 to the present, including solicitation cycle identifiers, program names, and operational date windows. It accepts optional filter parameters for program type, status, and program year.

### Use cases

- Look up cycle_name values to filter queries in the search topics API.
- Retrieve solicitation_cycle_id values to query solicitation release details.
- Identify active and upcoming SBIR/STTR solicitation submission windows.
- Compile historical DoD Broad Agency Announcement (BAA) records by fiscal or program year.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dodsbirsttr-mil/list-solicitations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `program` | string | No | Keep only this program. |
| `status` | string | No | Which list to return; default active. |
| `year` | number | No | Keep only cycles of this program year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 8,
  "observed_at_ms": 1798473522530,
  "program": null,
  "solicitations": [
    {
      "cycle_name": "DOD_STTR_2026_P1_CTX",
      "end_date": "2026-12-31T17:00:00Z",
      "open_topics_cycle": true,
      "out_of_cycle": null,
      "program": "STTR",
      "solicitation_cycle_id": 261,
      "solicitation_number": "26.TX",
      "start_date": "2026-04-13T22:00:00Z",
      "status": "active",
      "title": "DoW STTR 2026 CSO",
      "year": 2026
    }
  ],
  "source_url": "https://www.dodsbirsttr.mil/topics/api/public/topics/solicitations",
  "status": "active",
  "year": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of solicitation cycles returned in the response. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the data snapshot was captured. |
| `solicitations[].cycle_name` | Unique string identifier for the solicitation cycle, used as a filter in topic searches. |
| `solicitations[].solicitation_cycle_id` | Unique numeric identifier for the solicitation cycle. |
| `solicitations[].solicitation_number` | Official solicitation or BAA designation code. |
| `solicitations[].program` | Funding program designation, such as SBIR or STTR. |
| `solicitations[].start_date` | Opening date and time of the solicitation cycle in ISO 8601 UTC format. |
| `solicitations[].end_date` | Closing date and time of the solicitation cycle in ISO 8601 UTC format. |
| `solicitations[].status` | Current publication state of the solicitation, such as active. |
| `solicitations[].title` | Official descriptive title of the solicitation or announcement. |

### Notes

- If the status parameter is omitted, the API defaults to returning active solicitation cycles.
- Use the cycle_name values from this endpoint with [dodsbirsttr-mil/search-topics](search-topics.md), and solicitation_cycle_id values with [dodsbirsttr-mil/get-solicitation-releases](get-solicitation-releases.md).
- All start and end timestamps are returned in UTC following the ISO 8601 standard.
- Data comes from DoD SBIR/STTR topics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dodsbirsttr-mil/list-solicitations.json`](../../../catalog/models/dodsbirsttr-mil/list-solicitations.json) · Store page: https://www.sandbase.ai/model/dodsbirsttr-mil/list-solicitations
