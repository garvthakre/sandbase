# O*NET OnLine Crosswalk API: pricing, parameters and code examples

`onetonline/crosswalk` · data API · O*NET OnLine · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/o-net-online.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=onetonline%2Fcrosswalk#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Translate a military code (25B, 3D0X2), a SOC or DOT code, a degree program (CIP) or an apprenticeship or ESCO title into the civilian O*NET occupations it maps to.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=onetonline%2Fcrosswalk#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=onetonline%2Fcrosswalk#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "onetonline/crosswalk", "query": "25B", "system": "military"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('onetonline/crosswalk', {'query': '25B', 'system': 'military'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("onetonline/crosswalk", {
  "query": "25B",
  "system": "military"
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
	result, err := c.Run(ctx, "onetonline/crosswalk", sandbase.Params{
		"query": "25B",
		"system": "military",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/onetonline/crosswalk` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum source titles returned (default 100); broad title searches such as 'pilot' match thousands of military titles.  |
| `query` | string | yes | Code or title keyword in that classification, e.g. 25B, 15-1252, 030.162-010, 11.0701, nurse.  |
| `system` | string | yes | Source classification.  |
| `military_branch` | string |  | Military crosswalk only: restrict to one branch.  |

## Details

The O*NET OnLine Crosswalk API maps codes or job titles from external classifications to civilian O*NET-SOC occupations. It requires a search query and a target classification system, such as military MOS/ratings, 2018 SOC, DOT, or CIP education programs. The response returns matched source classifications alongside the corresponding O*NET-SOC codes and titles.

### Use cases

- Translate veteran military occupational codes (MOC) into equivalent civilian job roles for veteran hiring platforms.
- Map higher education program codes (CIP) to civilian career paths for university career counseling tools.
- Convert legacy Dictionary of Occupational Titles (DOT) codes into modern O*NET-SOC occupation identifiers.
- Link registered apprenticeship program codes (RAPIDS) to standard labor market occupation categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/onetonline/crosswalk" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "25B", "system": "military"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum source titles returned (default 100); broad title searches such as 'pilot' match thousands of military titles. |
| `military_branch` | string | No | Military crosswalk only: restrict to one branch. |
| `query` | string | Yes | Code or title keyword in that classification, e.g. 25B, 15-1252, 030.162-010, 11.0701, nurse. |
| `system` | string | Yes | Source classification. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "This includes information from O*NET OnLine by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA). Used under the CC BY 4.0 lic...",
  "classification": "Military Occupational Classification (MOC)",
  "count": 2,
  "license_url": "https://www.onetonline.org/help/license",
  "matches": [
    {
      "active": true,
      "code": "25B",
      "detail": "Army — Enlisted",
      "occupations": [
        {
          "bright_outlook": true,
          "code": "11-3021.00",
          "title": "Computer and Information Systems Managers",
          "url": "https://www.onetonline.org/link/summary/11-3021.00"
        }
      ],
      "title": "Information Technology Specialist"
    }
  ],
  "observed_at_ms": 1798441418640,
  "query": "25B",
  "source_url": "https://www.onetonline.org/crosswalk/MOC?s=25B",
  "system": "military",
  "total_matches": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `classification` | The full display name of the source classification system being crosswalked. |
| `count` | The number of matching source items returned in the current response. |
| `total_matches` | The total number of matches found in the system for the query. |
| `matches[].code` | The identifier code of the match in the external source classification system. |
| `matches[].title` | The title or role name associated with the source code. |
| `matches[].active` | Boolean flag indicating whether the source code is currently active or historical. |
| `matches[].detail` | Contextual branch or category details, such as military branch and rank group. |
| `matches[].occupations[].code` | The standard O*NET-SOC occupation code mapped to this source role. |
| `matches[].occupations[].title` | The standard O*NET-SOC occupation title. |
| `matches[].occupations[].bright_outlook` | Boolean flag indicating if O*NET designates this occupation as having rapid growth or numerous openings. |

### Notes

- The 'system' parameter accepts classification identifiers such as 'military', and military queries can optionally be filtered by branch via 'military_branch'.
- Results default to a maximum of 100 entries, but can be adjusted using the 'limit' parameter.
- You can fetch full task, skill, and credential data for returned O*NET-SOC codes using [onetonline/get-occupation-details](get-occupation-details.md).
- Data comes from O*NET OnLine and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/onetonline/crosswalk.json`](../../../catalog/models/onetonline/crosswalk.json) · Store page: https://www.sandbase.ai/model/onetonline/crosswalk
