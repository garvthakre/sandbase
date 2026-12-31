# OP.GG Champion Directory API: pricing, parameters and code examples

`op-gg/list-champions` · data API · OP.GG · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/op-gg.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=op-gg%2Flist-champions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Map champion names, ids and keys before calling get_champion_analysis or list_champion_leaderboard.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=op-gg%2Flist-champions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=op-gg%2Flist-champions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "op-gg/list-champions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('op-gg/list-champions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("op-gg/list-champions", {});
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
	result, err := c.Run(ctx, "op-gg/list-champions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/op-gg/list-champions` with the body above minus `model`.

## Details

This endpoint retrieves the complete catalog of League of Legends champions tracked by OP.GG, including numeric IDs, internal keys, display names, and release dates. It requires no input parameters.

### Use cases

- Resolving champion display names to internal keys and numeric IDs for downstream API calls.
- Populating local champion lookup tables or drop-down selection menus in user interfaces.
- Sorting and filtering champions based on their official release dates.
- Identifying internal string keys, such as MonkeyKing for Wukong, required for OP.GG query parameters.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/op-gg/list-champions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "champions": [
    {
      "id": 1,
      "key": "Annie",
      "name": "Annie",
      "release_date": "2010-07-13T09:00:00+09:00"
    }
  ],
  "count": 261,
  "lang": "en_US",
  "observed_at_ms": 1798476013440,
  "source": {
    "server": "https://mcp-api.op.gg/mcp",
    "tool": "lol_list_champions"
  },
  "url": "https://op.gg/lol/champions"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `champions[]` | List of champion catalog entries. |
| `champions[].id` | The unique numeric identifier assigned to the champion. |
| `champions[].key` | The internal string identifier used for the champion in OP.GG systems. |
| `champions[].name` | The standard localized display name of the champion. |
| `champions[].release_date` | The release date and time formatted as an ISO 8601 string with timezone offset. |
| `count` | Total number of champions returned in the response array. |
| `lang` | The language and locale code applied to the catalog (for example, en_US). |
| `observed_at_ms` | Unix timestamp in milliseconds when the catalog data was recorded. |

### Notes

- The request body is empty ({}) and the endpoint returns the entire champion roster in a single response without pagination.
- Internal string values from champions[].key are required when querying [op-gg/get-champion-analysis](get-champion-analysis.md).
- Numeric values from champions[].id can be used to filter player rankings in [op-gg/list-champion-leaderboard](list-champion-leaderboard.md).
- Data comes from OP.GG and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/op-gg/list-champions.json`](../../../catalog/models/op-gg/list-champions.json) · Store page: https://www.sandbase.ai/model/op-gg/list-champions
