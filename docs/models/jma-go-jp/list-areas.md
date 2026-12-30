# Japan Meteorological Agency List Areas API: pricing, parameters and code examples

`jma-go-jp/list-areas` · data API · Japan Meteorological Agency · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/japan-meteorological-agency.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jma-go-jp%2Flist-areas#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Finding the 6-digit JMA area code for a Japanese prefecture or city before calling get_forecast or get_warnings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jma-go-jp%2Flist-areas#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jma-go-jp%2Flist-areas#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jma-go-jp/list-areas"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jma-go-jp/list-areas', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jma-go-jp/list-areas", {});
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
	result, err := c.Run(ctx, "jma-go-jp/list-areas", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jma-go-jp/list-areas` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum area codes to return (default 25, max 100).  |
| `query` | string |  | Optional filter matching Japanese name, English name, or 6-digit code (e.g. Tokyo, Osaka).  |

## Details

This API lists and searches Japan Meteorological Agency (JMA) forecast offices and prefecture area codes. It accepts optional parameters to filter by name or code and to adjust the maximum number of results returned.

### Use cases

- Look up the 6-digit area code for a prefecture before requesting weather forecasts.
- Resolve an English or Japanese location name to its official JMA forecast office identifier.
- Retrieve parent region codes to establish geographical hierarchies between offices.
- Populate region selectors or dropdown menus for Japanese weather monitoring applications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jma-go-jp/list-areas" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum area codes to return (default 25, max 100). |
| `query` | string | No | Optional filter matching Japanese name, English name, or 6-digit code (e.g. Tokyo, Osaka). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 25,
  "items": [
    {
      "code": "011000",
      "en_name": "Soya",
      "name": "宗谷地方",
      "office_name": "稚内地方気象台",
      "parent_code": "010100"
    }
  ],
  "source_url": "https://www.jma.go.jp/bosai/common/const/area.json",
  "total": 58
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | The number of area records included in the current response. |
| `items` | List of JMA forecast office and prefecture area objects. |
| `items[].code` | The 6-digit numeric identifier for the forecast area as a string. |
| `items[].en_name` | The English romanized name of the forecast region. |
| `items[].name` | The official Japanese name of the forecast region. |
| `items[].office_name` | The Japanese name of the responsible local meteorological observatory. |
| `items[].parent_code` | The 6-digit code of the parent geographical district or prefecture. |
| `source_url` | The URL of the raw JMA reference dataset defining regional areas. |
| `total` | The total number of available area entries matching the search criteria. |

### Notes

- The query parameter filters against English names, Japanese names, or exact 6-digit codes.
- Results default to 25 items and can return up to a maximum limit of 100 items per request.
- Obtain an area code from this endpoint to supply as an input parameter to [jma-go-jp/get-forecast](get-forecast.md) or [jma-go-jp/get-warnings](get-warnings.md).
- Data comes from Japan Meteorological Agency and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jma-go-jp/list-areas.json`](../../../catalog/models/jma-go-jp/list-areas.json) · Store page: https://www.sandbase.ai/model/jma-go-jp/list-areas
