# BLS labor statistics Bls Surveys API: pricing, parameters and code examples

`bls/bls-surveys` · data API · BLS labor statistics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bls-labor-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bls%2Fbls-surveys#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To learn which survey abbreviation covers a topic (CU consumer prices, LA local unemployment, CE payroll employment, SM state employment, LN labor force, WP producer prices, AP average prices) before discovering series.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bls%2Fbls-surveys#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bls%2Fbls-surveys#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bls/bls-surveys"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bls/bls-surveys', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bls/bls-surveys", {});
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
	result, err := c.Run(ctx, "bls/bls-surveys", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bls/bls-surveys` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `survey` | string |  | Optional 2-letter survey abbreviation (LA, CU, CE, ...). When given, only that survey is returned, with its calculation flags. Pattern: ^[A-Za-z]{2}$.  |

## Details

Returns a directory of all Bureau of Labor Statistics surveys available through the public API, including their two-letter abbreviations and full names. Supplying an optional survey code narrows the response to that specific survey along with its calculation capabilities. It requires no mandatory parameters.

### Use cases

- Look up the two-letter survey prefix required to construct series identifiers for specific economic topics.
- Retrieve the list of supported survey prefixes before querying popular series or executing keyword searches.
- Check whether a specific BLS survey supports net-change, percent-change, or annual average calculations.
- Build user-facing dropdowns or lookup tables mapping survey codes to human-readable survey titles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bls/bls-surveys" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `survey` | string | No | Optional 2-letter survey abbreviation (LA, CU, CE, ...). When given, only that survey is returned, with its calculation flags. Pattern: ^[A-Za-z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 71,
  "observed_at_ms": 1798474741665,
  "source_url": "https://api.bls.gov/publicAPI/v2/surveys",
  "surveys": [
    {
      "survey_abbreviation": "AP",
      "survey_name": "Consumer Price Index - Average Price Data"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of surveys returned in the response array. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the survey data was fetched. |
| `source_url` | The origin URL for the Bureau of Labor Statistics public API endpoint. |
| `surveys` | The list of survey objects returned by the query. |
| `surveys[].survey_abbreviation` | The unique two-letter survey code used as the prefix for all associated series IDs. |
| `surveys[].survey_name` | The official descriptive name of the BLS survey program. |

### Notes

- The optional `survey` parameter must be an exact two-letter alphabetical code conforming to `^[A-Za-z]{2}$`.
- When omitted, the endpoint returns approximately 70 surveys across all BLS programs without pagination.
- Use the discovered survey abbreviations as inputs to [bls/bls-series-search](bls-series-search.md) and [bls/bls-top-picks](bls-top-picks.md).
- Data comes from BLS labor statistics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bls/bls-surveys.json`](../../../catalog/models/bls/bls-surveys.json) · Store page: https://www.sandbase.ai/model/bls/bls-surveys
