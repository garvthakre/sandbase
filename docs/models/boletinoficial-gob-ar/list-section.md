# Boletín Oficial de la Section Publications API: pricing, parameters and code examples

`boletinoficial-gob-ar/list-section` · data API · Boletín Oficial de la · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bolet-n-oficial-de-la.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boletinoficial-gob-ar%2Flist-section#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Browsing or filtering today's published decrees, laws, resolutions, or procurement notices in the Boletín Oficial de la República Argentina.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boletinoficial-gob-ar%2Flist-section#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boletinoficial-gob-ar%2Flist-section#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boletinoficial-gob-ar/list-section"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boletinoficial-gob-ar/list-section', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boletinoficial-gob-ar/list-section", {});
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
	result, err := c.Run(ctx, "boletinoficial-gob-ar/list-section", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/boletinoficial-gob-ar/list-section` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum notices to return (default 25, max 100).  |
| `query` | string |  | Optional case-insensitive filter matching issuing organism, resolution detail, or notice id.  |
| `section` | string |  | Gazette section to list (default primera).  |

## Details

This API lists recently published notices from the Argentine Official Gazette (Boletín Oficial de la República Argentina), covering official legislation and public procurement. It accepts optional parameters to choose the gazette section, filter by keyword or notice identifier, and set the maximum number of items returned.

### Use cases

- Monitoring daily decrees, resolutions, and laws published by Argentine federal ministries.
- Tracking newly posted public procurement notices and tender invitations.
- Searching published notices for specific government organisms or ministries.
- Collecting notice identifiers and URLs to feed downstream legal compliance pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boletinoficial-gob-ar/list-section" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum notices to return (default 25, max 100). |
| `query` | string | No | Optional case-insensitive filter matching issuing organism, resolution detail, or notice id. |
| `section` | string | No | Gazette section to list (default primera). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 25,
  "items": [
    {
      "detail": "Resolución 960/2026",
      "id": "352382",
      "organism": "MINISTERIO DE DEFENSA",
      "publication_date": "2026-12-28",
      "section": "primera",
      "url": "https://www.boletinoficial.gob.ar/detalleAviso/primera/352382/20261228"
    }
  ],
  "section": "primera",
  "source_url": "https://www.boletinoficial.gob.ar/seccion/primera",
  "total": 38
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | The number of notices returned in the current response. |
| `items[].id` | The unique numerical identifier assigned to the gazette notice, formatted as a string. |
| `items[].detail` | The notice heading, resolution number, or legal instrument description. |
| `items[].organism` | The government ministry, agency, or department issuing the notice. |
| `items[].publication_date` | The publication date of the notice in YYYY-MM-DD format. |
| `items[].section` | The gazette section containing the notice, such as 'primera' or 'tercera'. |
| `items[].url` | The full web URL to the original notice page on the official gazette website. |
| `total` | The total number of notices available for the selected section and query. |
| `source_url` | The URL of the official gazette section page corresponding to the request. |

### Notes

- The `limit` parameter defaults to 25 and accepts up to 100 items per request.
- The optional `query` parameter performs a case-insensitive search across the notice identifier, issuing organism, and resolution details.
- Notice identifiers from `items[].id` can be passed to [boletinoficial-gob-ar/get-notice](get-notice.md) to retrieve the complete notice text.
- Data comes from Boletín Oficial de la and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boletinoficial-gob-ar/list-section.json`](../../../catalog/models/boletinoficial-gob-ar/list-section.json) · Store page: https://www.sandbase.ai/model/boletinoficial-gob-ar/list-section
