# Nebraska Legislature List Senators API: pricing, parameters and code examples

`nebraskalegislature/list-senators` · data API · Nebraska Legislature · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nebraska-legislature.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nebraskalegislature%2Flist-senators#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Retrieving Nebraska state senators, their district numbers, and official landing page URLs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nebraskalegislature%2Flist-senators#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nebraskalegislature%2Flist-senators#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nebraskalegislature/list-senators"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nebraskalegislature/list-senators', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nebraskalegislature/list-senators", {});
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
	result, err := c.Run(ctx, "nebraskalegislature/list-senators", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nebraskalegislature/list-senators` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional filter matched against senator name or exact district number.  |

## Details

This API returns the roster of 49 senators serving in the Nebraska Unicameral Legislature, sorted by district number. It accepts an optional search string to filter senators by name or specific district number. Each entry includes the senator's name, legislative district, and official legislature profile URL.

### Use cases

- Identify the presiding Nebraska state senator for a specific legislative district number.
- Search for a senator's official government profile page by their name.
- Populate a representative lookup tool for Nebraska constituent advocacy platforms.
- Map bill sponsors identified in [nebraskalegislature/get-bill](get-bill.md) to their corresponding legislative districts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nebraskalegislature/list-senators" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Optional filter matched against senator name or exact district number. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 49,
  "items": [
    {
      "district": 1,
      "name": "Hallstrom, Bob",
      "profile_url": "https://nebraskalegislature.gov/senators/landing-pages/index.php?District=1"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of senator records returned in the response. |
| `items[]` | Array of senator profile records matching the search criteria. |
| `items[].district` | Legislative district number represented by the senator, ranging from 1 to 49. |
| `items[].name` | Full name of the senator, formatted as 'Last Name, First Name'. |
| `items[].profile_url` | Direct URL to the senator's official landing page on the Nebraska Legislature website. |

### Notes

- Omitting the query parameter or submitting an empty body returns all 49 state senators.
- The query parameter accepts either partial name matches or exact numeric district values.
- To look up statutory law or pending legislation introduced by these lawmakers, refer to [nebraskalegislature/get-bill](get-bill.md) and [nebraskalegislature/get-statute](get-statute.md).
- Data comes from Nebraska Legislature and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nebraskalegislature/list-senators.json`](../../../catalog/models/nebraskalegislature/list-senators.json) · Store page: https://www.sandbase.ai/model/nebraskalegislature/list-senators
