# CMS data.cms.gov Clinician Procedure Volume Utilization API: pricing, parameters and code examples

`data-cms/clinician-procedure-volume-utilization` · data API · CMS data.cms.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-data-cms-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cms%2Fclinician-procedure-volume-utilization#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up a clinician's reported Medicare procedure occurrences, not unique patients, quality or outcomes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fclinician-procedure-volume-utilization#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fclinician-procedure-volume-utilization#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cms/clinician-procedure-volume-utilization", "npi": "1003000639"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cms/clinician-procedure-volume-utilization', {'npi': '1003000639'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cms/clinician-procedure-volume-utilization", {
  "npi": "1003000639"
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
	result, err := c.Run(ctx, "data-cms/clinician-procedure-volume-utilization", sandbase.Params{
		"npi": "1003000639",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cms/clinician-procedure-volume-utilization` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `npi` | string | yes | Ten-digit National Provider Identifier for one clinician. Pattern: ^[12][0-9]{9}$.  |

## Details

This API returns Medicare procedure volume records and volume percentiles for individual clinicians from CMS public data. It requires a single 10-digit National Provider Identifier (NPI) as input.

### Use cases

- Assess a clinician's procedure experience based on reported Medicare occurrences.
- Determine national volume percentile rankings for specific surgical or clinical procedures.
- Filter out non-public rows using profile display flags before rendering public provider directories.
- Inspect lower and upper count boundaries when low-volume procedure counts (1–10) are suppressed.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cms/clinician-procedure-volume-utilization" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"npi": "1003000639"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `npi` | string | Yes | Ten-digit National Provider Identifier for one clinician. Pattern: ^[12][0-9]{9}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "npi": "1003000639",
  "procedures": [
    {
      "category": "Coronary artery bypass graft (CABG)",
      "count": 25,
      "count_max": 25,
      "count_min": 25,
      "count_reported": "25",
      "displayed_on_profile": true,
      "ind_pac_id": "8527252766",
      "volume_percentile": 76
    }
  ],
  "source_url": "https://data.cms.gov/provider-data/api/1/datastore/query/n0yb-util/0?conditions%5B0%5D%5Bproperty%5D=npi&conditions%5B0%5D%5Bvalue%5D=1003000639&limit=1500"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `npi` | Ten-digit National Provider Identifier of the clinician queried. |
| `procedures[].category` | Name or classification of the procedure performed. |
| `procedures[].count` | Reported procedure occurrence count during the 12-month observation window. |
| `procedures[].count_min` | Lower inclusive bound for the procedure count, used when low counts are suppressed. |
| `procedures[].count_max` | Upper inclusive bound for the procedure count, used when low counts are suppressed. |
| `procedures[].count_reported` | Raw procedure count value as published by CMS, formatted as a string. |
| `procedures[].displayed_on_profile` | Boolean flag indicating whether CMS approves showing this row on public-facing clinician profiles. |
| `procedures[].ind_pac_id` | Internal CMS individual Provider Enrollment, Chain, and Ownership System (PECOS) identification number. |
| `procedures[].volume_percentile` | Integer percentile rank (0 to 100) comparing the clinician's procedure volume against peers. |
| `source_url` | Direct data.cms.gov API endpoint URL used to retrieve the source record. |

### Notes

- The `npi` parameter must be a 10-digit string starting with 1 or 2 matching pattern `^[12][0-9]{9}$`.
- Rows with `displayed_on_profile` set to `false` should be filtered out when rendering clinician profiles.
- Counts reflect procedure occurrences over a rolling 12-month window subject to a 3-month claims processing lag; they do not measure unique patient counts or clinical quality.
- To view institutional procedure volumes instead of individual clinician counts, see [data-cms/clinician-procedure-volume-hospital](clinician-procedure-volume-hospital.md).
- Data comes from CMS data.cms.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cms/clinician-procedure-volume-utilization.json`](../../../catalog/models/data-cms/clinician-procedure-volume-utilization.json) · Store page: https://www.sandbase.ai/model/data-cms/clinician-procedure-volume-utilization
