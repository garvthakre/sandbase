# Supreme Court of India Judges Roster API: pricing, parameters and code examples

`sci-gov-in/list-judges` · data API · Supreme Court of India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/supreme-court-of-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sci-gov-in%2Flist-judges#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving the current roster of the Chief Justice of India and Supreme Court judges.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sci-gov-in%2Flist-judges#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sci-gov-in%2Flist-judges#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sci-gov-in/list-judges"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sci-gov-in/list-judges', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sci-gov-in/list-judges", {});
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
	result, err := c.Run(ctx, "sci-gov-in/list-judges", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sci-gov-in/list-judges` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional case-insensitive name filter.  |

## Details

This API returns the current sitting judges of the Supreme Court of India, including the Chief Justice of India. It accepts an optional name query string to filter the list of judges.

### Use cases

- Displaying the current roster of Supreme Court judges on a legal news website.
- Verifying the judicial title and role of a judge presiding over a case.
- Retrieving official portrait photos of sitting judges for an internal directory.
- Cross-referencing judicial names against rulings returned by the [sci-gov-in/list-latest-orders](list-latest-orders.md) API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sci-gov-in/list-judges" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Optional case-insensitive name filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 4,
  "items": [
    {
      "name": "Justice Surya Kant",
      "photo_url": "https://cdnbbsr.s3waas.gov.in/s3ec0490f1f4972d133619a60c30f3559e/uploads/2023/10/2025102910.jpg",
      "role": "Chief Justice of India"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of judge entries returned in the response array. |
| `items` | List containing records of Supreme Court judges and associated directory entries. |
| `items[].name` | The name or heading text associated with the entry, such as the judge's full title. |
| `items[].photo_url` | Direct URL to the official photograph image hosted on the government content delivery network. |
| `items[].role` | The judicial role held by the individual, such as 'Chief Justice of India' or 'Judge', or metadata like date of birth. |

### Notes

- The optional `query` parameter performs a case-insensitive text search against judge names.
- An empty request body `{}` retrieves the complete list of available records.
- Some entries in `items` may contain non-person metadata lines such as dates of birth formatted in `DD-MM-YYYY` instead of standard judge profiles.
- To review recent rulings authored by these judges, use the [sci-gov-in/list-latest-orders](list-latest-orders.md) endpoint.
- Data comes from Supreme Court of India and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sci-gov-in/list-judges.json`](../../../catalog/models/sci-gov-in/list-judges.json) · Store page: https://www.sandbase.ai/model/sci-gov-in/list-judges
