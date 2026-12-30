# Path of Exile 2 List Leagues API: pricing, parameters and code examples

`pathofexile2/list-leagues` · data API · Path of Exile 2 · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/path-of-exile-2.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pathofexile2%2Flist-leagues#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use to get the currently active Path of Exile 2 challenge, hardcore, and standard leagues and official hub content sections.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pathofexile2%2Flist-leagues#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pathofexile2%2Flist-leagues#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pathofexile2/list-leagues"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pathofexile2/list-leagues', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pathofexile2/list-leagues", {});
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
	result, err := c.Run(ctx, "pathofexile2/list-leagues", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pathofexile2/list-leagues` with the body above minus `model`.

## Details

This API returns the currently active Path of Exile 2 leagues and active official hub content section identifiers. It takes no request parameters or query arguments.

### Use cases

- Populate league selection dropdown menus in character planners or trade tools.
- Check whether a specific seasonal or hardcore league is currently live.
- Automate notifications when a new challenge league launches.
- Determine which promotional or announcement hub modules are active on the official website.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pathofexile2/list-leagues" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "available_content": [
    "league-announcement"
  ],
  "leagues": [
    {
      "id": "Conquerors of Wraeclast",
      "realm": "poe2",
      "text": "Conquerors of Wraeclast"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `available_content` | List of string identifiers for currently active official hub content modules. |
| `available_content[]` | Identifier slug for a specific content module, such as a mystery box or league announcement. |
| `leagues` | List of objects describing each currently active game league. |
| `leagues[].id` | Unique string identifier for the league, matching the ID used in trade queries. |
| `leagues[].realm` | Game realm identifier where the league is hosted, such as 'poe2'. |
| `leagues[].text` | Display name of the league as shown in game interfaces. |

### Notes

- The endpoint takes an empty JSON object or no body and does not support query parameters.
- All active leagues and content modules are returned in a single response without pagination.
- To track updates and version releases corresponding to active leagues, see [pathofexile2/list-patch-notes](list-patch-notes.md).
- To check official league news and events referenced in hub content, use [pathofexile2/list-announcements](list-announcements.md).
- Data comes from Path of Exile 2 and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pathofexile2/list-leagues.json`](../../../catalog/models/pathofexile2/list-leagues.json) · Store page: https://www.sandbase.ai/model/pathofexile2/list-leagues
