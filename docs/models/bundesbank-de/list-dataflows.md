# Deutsche Bundesbank Statistics & List Dataflows API: pricing, parameters and code examples

`bundesbank-de/list-dataflows` · data API · Deutsche Bundesbank Statistics & · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/deutsche-bundesbank-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bundesbank-de%2Flist-dataflows#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering Bundesbank statistical dataset IDs (such as BBEX3 for exchange rates, BBSSY/BBSIS for bond yields, BBBK1 for banking statistics) before calling get_series.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bundesbank-de%2Flist-dataflows#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bundesbank-de%2Flist-dataflows#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bundesbank-de/list-dataflows"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bundesbank-de/list-dataflows', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bundesbank-de/list-dataflows", {});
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
	result, err := c.Run(ctx, "bundesbank-de/list-dataflows", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bundesbank-de/list-dataflows` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum dataflows to return (default 50).  |
| `query` | string |  | Optional case-insensitive filter matching dataflow ID, English name, or German name (e.g. 'exchange', 'interest', 'BBEX3').  |

## Details

This endpoint returns a list of Deutsche Bundesbank SDMX statistical dataflows, including dataset identifiers, versions, and names in both English and German. It requires no mandatory parameters, but accepts an optional keyword filter and a limit parameter to control response size.

### Use cases

- Locating dataset identifiers like BBEX3 or BBBK1 before requesting statistical time series.
- Searching for available Bundesbank dataflows using English or German topic keywords.
- Auditing the full catalog of statistical data collections published by the Bundesbank.
- Verifying the current version strings of specific dataflow definitions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bundesbank-de/list-dataflows" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum dataflows to return (default 50). |
| `query` | string | No | Optional case-insensitive filter matching dataflow ID, English name, or German name (e.g. 'exchange', 'interest', 'BBEX3'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "agency": "BBK",
      "id": "BBAF3",
      "name_de": "Gesamtwirtschaftliche Finanzierungsrechnung - Internetzeitreihen",
      "name_en": "Financial Accounts - internet time series",
      "version": "1.0"
    }
  ],
  "returned": 50,
  "total": 94,
  "url": "https://api.statistiken.bundesbank.de/rest/metadata/dataflow/BBK?detail=allstubs"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of statistical dataflow metadata objects. |
| `items[].agency` | Identifier of the maintenance agency, typically BBK for the Deutsche Bundesbank. |
| `items[].id` | Unique alphanumeric identifier for the dataflow. |
| `items[].name_de` | Full title of the dataflow in German. |
| `items[].name_en` | Full title of the dataflow in English. |
| `items[].version` | Version string of the dataflow structure definition. |
| `returned` | Count of dataflow objects returned in the current response. |
| `total` | Total number of available dataflows matching the request. |
| `url` | Source URL of the Bundesbank SDMX REST endpoint queried. |

### Notes

- Dataflow IDs retrieved from this endpoint (such as BBEX3 or BBSSY) can be passed directly to [bundesbank-de/get-series](get-series.md).
- The `limit` parameter defaults to 50 if omitted.
- The `query` filter performs a case-insensitive match against the `id`, `name_en`, and `name_de` fields.
- Data comes from Deutsche Bundesbank Statistics & and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bundesbank-de/list-dataflows.json`](../../../catalog/models/bundesbank-de/list-dataflows.json) · Store page: https://www.sandbase.ai/model/bundesbank-de/list-dataflows
