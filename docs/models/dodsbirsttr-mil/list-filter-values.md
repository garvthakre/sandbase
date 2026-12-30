# DoD SBIR/STTR topics List Filter Values API: pricing, parameters and code examples

`dodsbirsttr-mil/list-filter-values` · data API · DoD SBIR/STTR topics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dod-sbir-sttr-topics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dodsbirsttr-mil%2Flist-filter-values#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve human filter labels to the ids search_topics expects.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dodsbirsttr-mil%2Flist-filter-values#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dodsbirsttr-mil%2Flist-filter-values#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dodsbirsttr-mil/list-filter-values"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dodsbirsttr-mil/list-filter-values', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dodsbirsttr-mil/list-filter-values", {});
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
	result, err := c.Run(ctx, "dodsbirsttr-mil/list-filter-values", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dodsbirsttr-mil/list-filter-values` with the body above minus `model`.

## Details

This endpoint returns reference lookup dictionaries for DoD SBIR/STTR topics, covering components, focus areas, technology areas, and release statuses. It takes no request parameters. Use this data to retrieve the specific string and integer identifiers required by topic search queries.

### Use cases

- Populate dynamic filter dropdowns in a topic discovery user interface.
- Resolve human-readable agency names to valid component codes before executing queries.
- Map numeric topic status identifiers to display labels such as Pre-Release, Open, or Closed.
- Synchronize internal taxonomy caches with official DoD technology and focus area definitions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dodsbirsttr-mil/list-filter-values" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "components": [
    {
      "archived": false,
      "id": "ARMY",
      "label": "ARMY"
    }
  ],
  "focus_areas": [
    {
      "id": 13,
      "label": "5G"
    }
  ],
  "observed_at_ms": 1798473520473,
  "source_url": "https://www.dodsbirsttr.mil/core/api/public/dropdown/",
  "statuses": [
    {
      "id": 592,
      "key": "pre_release",
      "label": "Pre-Release"
    }
  ],
  "technology_areas": [
    {
      "id": 1,
      "label": "Air Platform"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `components[].id` | String code identifying the defense component or agency, such as "ARMY" or "DARPA". |
| `components[].label` | Human-readable display name for the defense component. |
| `components[].archived` | Boolean flag indicating if the defense component is inactive or retired. |
| `focus_areas[].id` | Numeric identifier for the focus area. |
| `focus_areas[].label` | Human-readable name of the topic focus area. |
| `statuses[].id` | Numeric identifier for the solicitation or topic release status. |
| `statuses[].key` | Machine-readable snake_case identifier for the release status, such as "pre_release" or "open". |
| `statuses[].label` | Human-readable display label for the release status. |
| `technology_areas[].id` | Numeric identifier for the technology area. |
| `technology_areas[].label` | Human-readable name of the technology area. |

### Notes

- This endpoint accepts an empty request body and requires no query parameters.
- The output is not paginated; all available filter categories and options are returned in a single response.
- Pass the extracted `id` values into [dodsbirsttr-mil/search-topics](search-topics.md) to filter topic searches.
- Data comes from DoD SBIR/STTR topics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dodsbirsttr-mil/list-filter-values.json`](../../../catalog/models/dodsbirsttr-mil/list-filter-values.json) · Store page: https://www.sandbase.ai/model/dodsbirsttr-mil/list-filter-values
