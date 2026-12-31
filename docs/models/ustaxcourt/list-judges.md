# United States Tax Court Judge Directory API: pricing, parameters and code examples

`ustaxcourt/list-judges` · data API · United States Tax Court · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/united-states-tax-court.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ustaxcourt%2Flist-judges#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Finding current US Tax Court judges, their titles, and official biography profile URLs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ustaxcourt%2Flist-judges#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ustaxcourt%2Flist-judges#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ustaxcourt/list-judges"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ustaxcourt/list-judges', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ustaxcourt/list-judges", {});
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
	result, err := c.Run(ctx, "ustaxcourt/list-judges", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ustaxcourt/list-judges` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional case-insensitive substring filter matched against judge name or role.  |

## Details

This API returns a list of current United States Tax Court judges along with their titles and court biography links. It requires no mandatory parameters, but accepts an optional search query to filter the roster by judge name or role. The response provides active, senior, and special trial judges.

### Use cases

- Verifying the current judicial title and active status of a presiding US Tax Court judge.
- Retrieving official court biography links for legal research and case background preparation.
- Filtering US Tax Court judges by specific roles such as Chief Judge or Special Trial Judge.
- Populating internal legal directories and judicial databases with current tax court roster data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ustaxcourt/list-judges" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Optional case-insensitive substring filter matched against judge name or role. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 35,
  "items": [
    {
      "name": "Patrick J. Urda",
      "profile_url": "https://www.ustaxcourt.gov/judges/17/urda/",
      "role": "Chief Judge"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of judge records returned in the response matching the query criteria. |
| `items[]` | An array of judge profile objects. |
| `items[].name` | The full name of the judge, including any middle initials. |
| `items[].profile_url` | The absolute HTTPS URL pointing to the judge's official biography page on the US Tax Court website. |
| `items[].role` | The current judicial title or position held, such as Chief Judge or Judge. |

### Notes

- The `query` parameter performs a case-insensitive substring search across both the `name` and `role` fields.
- When no `query` parameter is supplied, the API returns the entire roster of US Tax Court judges.
- Results are not paginated; all matching entries are returned together in the `items` array.
- Data comes from United States Tax Court and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ustaxcourt/list-judges.json`](../../../catalog/models/ustaxcourt/list-judges.json) · Store page: https://www.sandbase.ai/model/ustaxcourt/list-judges
