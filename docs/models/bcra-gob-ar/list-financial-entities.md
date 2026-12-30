# Central Bank of Argentina List Financial Entities API: pricing, parameters and code examples

`bcra-gob-ar/list-financial-entities` · data API · Central Bank of Argentina · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/central-bank-of-argentina.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bcra-gob-ar%2Flist-financial-entities#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Looking up official BCRA bank codes and institution names in Argentina.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bcra-gob-ar%2Flist-financial-entities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bcra-gob-ar%2Flist-financial-entities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bcra-gob-ar/list-financial-entities"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bcra-gob-ar/list-financial-entities', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bcra-gob-ar/list-financial-entities", {});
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
	result, err := c.Run(ctx, "bcra-gob-ar/list-financial-entities", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bcra-gob-ar/list-financial-entities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum entities to return (default 25, max 100).  |
| `query` | string |  | Optional case-insensitive institution name or code filter (e.g. BBVA, Galicia, Nacion).  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |

## Details

This API returns a list of Central Bank of Argentina (BCRA) regulated financial institutions, providing their official entity codes and registered names. It accepts optional parameters to filter by entity name or code, as well as pagination controls via limit and offset. No parameters are required to fetch the default list of entities.

### Use cases

- Validating official BCRA financial institution codes during routing and payment processing in Argentina.
- Populating bank selection dropdowns in Argentine fintech and onboarding forms.
- Resolving partial or informal bank names to their registered legal entity names.
- Mapping internal corporate bank registries to official central bank entity numbers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bcra-gob-ar/list-financial-entities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum entities to return (default 25, max 100). |
| `offset` | number | No | Zero-based pagination offset (default 0). |
| `query` | string | No | Optional case-insensitive institution name or code filter (e.g. BBVA, Galicia, Nacion). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 25,
  "items": [
    {
      "entity_code": 297,
      "name": "BANCO BANEX S.A."
    }
  ],
  "limit": 25,
  "offset": 0,
  "source_url": "https://api.bcra.gob.ar/cheques/v1.0/entidades",
  "total": 59
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | Number of financial institution records returned in the current page. |
| `items[]` | List of financial institutions matching the query. |
| `items[].entity_code` | Official numeric identifier assigned to the institution by the BCRA. |
| `items[].name` | Official registered legal name of the financial institution. |
| `limit` | The maximum number of items requested for the current response page. |
| `offset` | Zero-based pagination index indicating the starting point of the returned items. |
| `source_url` | The upstream BCRA API URL providing the entity dataset. |
| `total` | Total count of financial entities matching the query across all pages. |

### Notes

- Pagination uses zero-based indexing via `offset`, with `limit` defaulting to 25 and capped at 100.
- The `query` parameter supports case-insensitive partial string searches against both institution names and numeric codes.
- For macroeconomic indicators and monetary tracking from the central bank, refer to [bcra-gob-ar/list-variables](list-variables.md).
- Data comes from Central Bank of Argentina and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bcra-gob-ar/list-financial-entities.json`](../../../catalog/models/bcra-gob-ar/list-financial-entities.json) · Store page: https://www.sandbase.ai/model/bcra-gob-ar/list-financial-entities
