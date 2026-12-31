# SUNAT Peru Tax & Customs Operational Notices API: pricing, parameters and code examples

`sunat-gob-pe/list-notices` · data API · SUNAT Peru Tax & Customs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sunat-peru-tax-customs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sunat-gob-pe%2Flist-notices#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring SUNAT operational advisories, filing notices, service updates, and tax announcements.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sunat-gob-pe%2Flist-notices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sunat-gob-pe%2Flist-notices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sunat-gob-pe/list-notices"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sunat-gob-pe/list-notices', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sunat-gob-pe/list-notices", {});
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
	result, err := c.Run(ctx, "sunat-gob-pe/list-notices", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sunat-gob-pe/list-notices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum notices to return (default 20).  |
| `query` | string |  | Optional case-insensitive keyword filter on notice summary or date.  |

## Details

This API retrieves official institutional announcements, service advisories, and taxpayer notices published by Peru's tax and customs agency (SUNAT). It accepts optional parameters to filter notices by keyword or date and to limit the total number of records returned.

### Use cases

- Tracking scheduled maintenance and unplanned downtime for SUNAT online filing portals.
- Alerting accounting teams to emergency tax deadline extensions or regional office closures.
- Filtering official communications for keywords related to customs procedures or specific tax regimes.
- Archiving public notices and institutional bulletins issued by SUNAT for compliance auditing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sunat-gob-pe/list-notices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum notices to return (default 20). |
| `query` | string | No | Optional case-insensitive keyword filter on notice summary or date. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "date": "24/12/2026",
      "summary": "La Superintendencia Nacional de Aduanas y de Administración Tributaria (SUNAT) convoca a las personas naturales y jurídicas interesadas en participar en el p...",
      "url": "https://www.sunat.gob.pe/mensajes/diciembre/2026/aviso-ti-241226.html"
    }
  ],
  "returned": 20,
  "total": 109,
  "url": "https://www.sunat.gob.pe/mensajes/mensajes-SUNAT.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of published SUNAT notice records matching the request criteria. |
| `items[].date` | Publication date of the notice, formatted as DD/MM/YYYY. |
| `items[].summary` | Brief excerpt or leading text summarizing the content of the notice. |
| `items[].url` | Full web URL directing to the complete text of the notice on the SUNAT portal. |
| `returned` | Number of notice items returned in this response. |
| `total` | Total count of notices available matching the query on the source page. |
| `url` | Source URL of the SUNAT notices bulletin board queried for the data. |

### Notes

- The 'limit' parameter defaults to 20 when omitted from the request body.
- The 'query' parameter performs a case-insensitive search across both the summary text and the publication date.
- For tracking scheduled tax obligations alongside unplanned system advisories, use [sunat-gob-pe/list-tax-calendar](list-tax-calendar.md).
- Data comes from SUNAT Peru Tax & Customs and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sunat-gob-pe/list-notices.json`](../../../catalog/models/sunat-gob-pe/list-notices.json) · Store page: https://www.sandbase.ai/model/sunat-gob-pe/list-notices
