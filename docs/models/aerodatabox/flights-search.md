# AeroDataBox Flights Search API: pricing, parameters and code examples

`aerodatabox/flights-search` · data API · AeroDataBox · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aerodatabox.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aerodatabox%2Fflights-search#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Find flight numbers that start with some characters, to confirm a number exists before asking for its status.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aerodatabox%2Fflights-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aerodatabox%2Fflights-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aerodatabox/flights-search", "q": "UA3"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aerodatabox/flights-search', {'q': 'UA3'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aerodatabox/flights-search", {
  "q": "UA3"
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
	result, err := c.Run(ctx, "aerodatabox/flights-search", sandbase.Params{
		"q": "UA3",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aerodatabox/flights-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Start of a flight number, at least 2 characters, such as UA3.  |
| `limit` | number |  | Most flight numbers to return, from 1 to 100. Default 10.  |

## Details

The AeroDataBox Flights Search API returns a list of known flight numbers matching a specified prefix string. It requires a search query `q` of at least two characters and accepts an optional `limit` parameter to restrict the result count. The API provides flight numbers only and does not return flight status, schedules, or route details.

### Use cases

- Autocompleting flight numbers in a search box as users type an airline code and number.
- Verifying that a flight number exists before querying detailed status or tracking APIs.
- Generating a dropdown of possible flight numbers for a specific airline prefix.
- Sanitizing user input by matching partial flight numbers against registered flights.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aerodatabox/flights-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "UA3"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `q` | string | Yes | Start of a flight number, at least 2 characters, such as UA3. |
| `limit` | number | No | Most flight numbers to return, from 1 to 100. Default 10. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "number": "UA 3"
    }
  ],
  "searchBy": "UA3"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of flight items returned in the response. |
| `items` | The list of flight records matching the requested prefix. |
| `items[]` | An individual flight record containing flight identification information. |
| `items[].number` | The flight number string, formatted with the airline code and flight digits separated by a space. |
| `searchBy` | The exact query prefix string used to generate the search results. |

### Notes

- The search prefix parameter `q` requires at least 2 characters, such as an airline IATA code followed by a digit.
- The `limit` parameter accepts integer values from 1 to 100 and defaults to 10 if omitted.
- When no flight numbers match the prefix, the API returns an empty `items` list with `count` set to 0.
- Data comes from AeroDataBox and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aerodatabox/flights-search.json`](../../../catalog/models/aerodatabox/flights-search.json) · Store page: https://www.sandbase.ai/model/aerodatabox/flights-search
