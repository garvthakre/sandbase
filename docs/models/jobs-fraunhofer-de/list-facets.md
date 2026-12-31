# Fraunhofer jobs Filter Facets API: pricing, parameters and code examples

`jobs-fraunhofer-de/list-facets` · data API · Fraunhofer jobs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fraunhofer-jobs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jobs-fraunhofer-de%2Flist-facets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To discover valid institute, state and entry-level filter values (and how many postings each has) before search_jobs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jobs-fraunhofer-de%2Flist-facets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jobs-fraunhofer-de%2Flist-facets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jobs-fraunhofer-de/list-facets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jobs-fraunhofer-de/list-facets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jobs-fraunhofer-de/list-facets", {});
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
	result, err := c.Run(ctx, "jobs-fraunhofer-de/list-facets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jobs-fraunhofer-de/list-facets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string |  | de_DE lists German-language postings and labels (Bayern); en_US the English ones (Bavaria).  |

## Details

This endpoint returns available search filter categories and their valid values alongside site-wide job posting counts for a specified UI locale. It accepts an optional locale parameter to retrieve filters and labels in German or English.

### Use cases

- Populating filter dropdowns and selection controls in a job board interface.
- Discovering valid filter values before querying the search endpoint.
- Displaying the total distribution of active job openings across German federal states and institutes.
- Evaluating the volume of opportunities available for thesis students and PhD candidates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jobs-fraunhofer-de/list-facets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | de_DE lists German-language postings and labels (Bayern); en_US the English ones (Bavaria). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "facets": {
    "area": [
      {
        "count": 527,
        "label": null,
        "value": "Angewandte Wissenschaft"
      }
    ],
    "entry_level": [
      {
        "count": 200,
        "label": null,
        "value": "Bachelor- & Masterarbeiten"
      }
    ],
    "institute": [
      {
        "count": 2,
        "label": null,
        "value": "AISEC - Angewandte und Integrierte Sicherheit"
      }
    ],
    "language": [
      {
        "count": 621,
        "label": "Deutsch",
        "value": "de"
      }
    ],
    "phd_intention": [
      {
        "count": 102,
        "label": null,
        "value": "Ja"
      }
    ],
    "state": [
      {
        "count": 165,
        "label": null,
        "value": "Baden-Württemberg"
      }
    ]
  },
  "locale": "de_DE",
  "observed_at_ms": 1798473112165,
  "total_postings": 621
}
```

### Response fields

| Field | Meaning |
|---|---|
| `facets.area[].value` | Exact filter string representing a functional area or field of activity. |
| `facets.area[].count` | Total number of active job postings matching this activity area across the platform. |
| `facets.entry_level[].value` | Filter string representing a career entry level, such as student theses or direct entry. |
| `facets.institute[].value` | Filter string identifying a specific Fraunhofer institute. |
| `facets.state[].value` | Name of the German federal state where jobs are located. |
| `facets.phd_intention[].value` | Filter string indicating whether the role accommodates pursuing a doctorate. |
| `locale` | The locale code used to display labels and filter values, such as de_DE or en_US. |
| `total_postings` | Total count of active job postings indexed for the specified locale. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the facet counts were recorded. |

### Notes

- Facet counts represent total site-wide postings for the given locale and are not scoped to a specific search term.
- Filter strings returned in this endpoint correspond to valid filter inputs accepted by [jobs-fraunhofer-de/search-jobs](search-jobs.md).
- Setting the locale to en_US translates both facet values and labels (for example, "Bavaria" instead of "Bayern").
- Data comes from Fraunhofer jobs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jobs-fraunhofer-de/list-facets.json`](../../../catalog/models/jobs-fraunhofer-de/list-facets.json) · Store page: https://www.sandbase.ai/model/jobs-fraunhofer-de/list-facets
