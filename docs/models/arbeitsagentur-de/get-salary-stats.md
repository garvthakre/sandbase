# Bundesagentur für Arbeit Salary Statistics API: pricing, parameters and code examples

`arbeitsagentur-de/get-salary-stats` · data API · Bundesagentur für Arbeit · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bundesagentur-f-r-arbeit.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=arbeitsagentur-de%2Fget-salary-stats#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Get gross monthly salary percentiles, median earnings, and skill levels from German Entgeltatlas data using a 5-digit KldB occupation code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=arbeitsagentur-de%2Fget-salary-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=arbeitsagentur-de%2Fget-salary-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "arbeitsagentur-de/get-salary-stats", "kldb": "43102"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('arbeitsagentur-de/get-salary-stats', {'kldb': '43102'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("arbeitsagentur-de/get-salary-stats", {
  "kldb": "43102"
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
	result, err := c.Run(ctx, "arbeitsagentur-de/get-salary-stats", sandbase.Params{
		"kldb": "43102",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/arbeitsagentur-de/get-salary-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kldb` | string | yes | 5-digit German KldB 2010 occupation code (e.g. 43102).  |

## Details

This API retrieves official German Entgeltatlas gross monthly salary statistics for a specific occupation. It accepts a single 5-digit German Klassifikation der Berufe (KldB) 2010 occupation code. Responses return the median, 25th percentile, and 75th percentile earnings in euros alongside the sample size and skill level.

### Use cases

- Benchmarking proposed compensation packages against federal German wage data for specific job roles.
- Displaying official salary ranges on job boards and career advisory platforms.
- Analyzing wage distributions across technical and non-technical professions for workforce planning.
- Evaluating employee salary expectations against national percentiles during recruitment screening.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/arbeitsagentur-de/get-salary-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"kldb": "43102"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kldb` | string | Yes | 5-digit German KldB 2010 occupation code (e.g. 43102). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "kldb": "43102",
  "median_eur": 5189,
  "performance_level": "Fachkraft",
  "q25_eur": 4101,
  "q75_eur": 6741,
  "region": "Deutschland",
  "sample_size": 87062
}
```

### Response fields

| Field | Meaning |
|---|---|
| `kldb` | The 5-digit KldB 2010 occupation classification code queried. |
| `median_eur` | Median gross monthly salary for the occupation, expressed as an integer in euros. |
| `performance_level` | Standard skill level or qualification tier associated with the position (for example, 'Fachkraft'). |
| `q25_eur` | The 25th percentile gross monthly salary in euros, representing the lower quartile. |
| `q75_eur` | The 75th percentile gross monthly salary in euros, representing the upper quartile. |
| `region` | Geographic scope of the salary statistics, such as 'Deutschland'. |
| `sample_size` | Total count of full-time employee wage records included in the statistical calculation. |

### Notes

- The input `kldb` parameter must be formatted as a 5-digit string according to the KldB 2010 classification system.
- Monetary values (`median_eur`, `q25_eur`, `q75_eur`) reflect gross monthly pay in euros for full-time employees.
- You can look up valid 5-digit KldB codes for specific job titles using [arbeitsagentur-de/search-occupations](search-occupations.md).
- Data comes from Bundesagentur für Arbeit and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/arbeitsagentur-de/get-salary-stats.json`](../../../catalog/models/arbeitsagentur-de/get-salary-stats.json) · Store page: https://www.sandbase.ai/model/arbeitsagentur-de/get-salary-stats
