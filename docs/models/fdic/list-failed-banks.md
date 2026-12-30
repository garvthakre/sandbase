# FDIC Official Portal List Failed Banks API: pricing, parameters and code examples

`fdic/list-failed-banks` · data API · FDIC Official Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fdic-official-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fdic%2Flist-failed-banks#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking recent FDIC bank failures, acquiring institutions, closing dates, and links to failed bank resolution pages.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fdic%2Flist-failed-banks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fdic%2Flist-failed-banks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fdic/list-failed-banks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fdic/list-failed-banks', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fdic/list-failed-banks", {});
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
	result, err := c.Run(ctx, "fdic/list-failed-banks", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fdic/list-failed-banks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `limit` | number |  | Limit.  |
| `query` | string |  | Query.  |
| `state` | string |  | State.  |

## Details

This API returns a list of failed FDIC-insured institutions ordered with the newest closing dates first. Requests can be filtered by bank name or keyword search and by state. It also supports pagination parameters to control page index and batch size.

### Use cases

- Identify which institutions acquired the assets and deposits of recently closed banks.
- Monitor bank closure events and trends within a specific state.
- Retrieve FDIC certificate numbers and fund codes for financial risk analysis.
- Access direct links to official FDIC resolution web pages for individual failed banks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fdic/list-failed-banks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `page` | number | No | Page. |
| `query` | string | No | Query. |
| `state` | string | No | State. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "acquiring_institution": "First-Citizens Bank & Trust Company",
      "bank_name": "United Fidelity Bank, fsb",
      "cert": "29566",
      "city": "Evansville",
      "closing_date": "November 27, 2026",
      "detail_url": "https://www.fdic.gov/bank-failures/failed-bank-list/united-fidelity-bank-fsb",
      "fund": "10556",
      "state": "Indiana"
    }
  ],
  "page": 0,
  "source_url": "https://www.fdic.gov/bank-failures/failed-bank-list?items_per_page=10"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of bank failure records returned in the current response. |
| `page` | The zero-indexed page number of the current response. |
| `source_url` | The FDIC website URL corresponding to the fetched dataset. |
| `items[].bank_name` | The legal name of the failed banking institution. |
| `items[].cert` | The unique FDIC certificate number assigned to the bank. |
| `items[].acquiring_institution` | The name of the entity that acquired the failed bank's deposits and assets, or null if not assumed. |
| `items[].closing_date` | The date the bank was closed by regulatory authorities, formatted as Month Day, Year. |
| `items[].city` | The city where the failed bank's headquarters was located. |
| `items[].state` | The full state name where the failed bank's headquarters was located. |
| `items[].detail_url` | The direct URL to the FDIC failed bank information page for this institution. |

### Notes

- Pagination uses a zero-indexed `page` parameter and a numeric `limit` parameter.
- You can narrow records using the `state` parameter or free-text matching via the `query` parameter.
- To retrieve official public statements about regulatory closures and enforcement actions, check [fdic/list-press-releases](list-press-releases.md).
- Data comes from FDIC Official Portal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fdic/list-failed-banks.json`](../../../catalog/models/fdic/list-failed-banks.json) · Store page: https://www.sandbase.ai/model/fdic/list-failed-banks
