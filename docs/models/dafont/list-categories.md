# DaFont List Categories API: pricing, parameters and code examples

`dafont/list-categories` · data API · DaFont · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dafont.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dafont%2Flist-categories#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering valid category_id values for browse_fonts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dafont%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dafont%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dafont/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dafont/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dafont/list-categories", {});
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
	result, err := c.Run(ctx, "dafont/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dafont/list-categories` with the body above minus `model`.

## Details

This API returns all font theme categories available on DaFont along with their parent groups and web addresses. Each record provides the category name and its unique numeric identifier. The endpoint requires no input parameters.

### Use cases

- Look up valid category IDs to pass into font browsing endpoints.
- Construct categorized navigation menus and theme filters in a design interface.
- Map internal design asset tags to standard DaFont font themes.
- Generate direct links to DaFont category pages for external browsing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dafont/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "group": "Fancy",
      "id": 101,
      "name": "Cartoon",
      "url": "https://www.dafont.com/theme.php?cat=101"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List containing all available font theme categories. |
| `items[].group` | The parent group or broad classification that the category belongs to. |
| `items[].id` | Unique integer identifier for the font category. |
| `items[].name` | Display name of the specific font theme category. |
| `items[].url` | Web URL pointing to the theme's listing page on DaFont. |

### Notes

- The endpoint takes an empty JSON object `{}` as input and does not accept query parameters.
- The entire taxonomy is returned in a single response with no pagination.
- Use the values from `items[].id` as the category filter when querying [dafont/browse-fonts](browse-fonts.md).
- Data comes from DaFont and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dafont/list-categories.json`](../../../catalog/models/dafont/list-categories.json) · Store page: https://www.sandbase.ai/model/dafont/list-categories
