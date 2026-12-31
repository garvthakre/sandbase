# SAT Mexico Regimen Catalog API: pricing, parameters and code examples

`sat-gob-mx/list-regimenes` · data API · SAT Mexico · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sat-mexico.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sat-gob-mx%2Flist-regimenes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate regimes (23 at recording) or resolve a regime slug to its entity code before calling `regimen` or `material`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sat-gob-mx%2Flist-regimenes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sat-gob-mx%2Flist-regimenes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sat-gob-mx/list-regimenes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sat-gob-mx/list-regimenes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sat-gob-mx/list-regimenes", {});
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
	result, err := c.Run(ctx, "sat-gob-mx/list-regimenes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sat-gob-mx/list-regimenes` with the body above minus `model`.

## Details

This API returns the full directory of tax regime pages published on the Mexican SAT portal for individuals (personas físicas) and corporations (personas morales). Each entry provides identifiers including the entity code, URL slug, taxpayer classification, and public link. The endpoint requires no input parameters.

### Use cases

- Resolve a tax regime slug to its entity code prior to querying detailed guidance in sat-gob-mx/regimen.
- Build regime selection menus for Mexican invoicing and tax accounting software.
- Catalog all active SAT tax regimes categorized by individual or corporate taxpayer type.
- Retrieve direct public SAT portal URLs for regulatory compliance and documentation audits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sat-gob-mx/list-regimenes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "MX",
  "language": "es",
  "observed_at_ms": 1798473527141,
  "regimenes": [
    {
      "entity": "RPFAE612",
      "id": "1",
      "published": true,
      "regimen_name": "Personas Físicas con Actividades Empresariales y Profesionales",
      "slug": "pf-actividades-empresariales-y-profesionales",
      "taxpayer_key": "003",
      "taxpayer_type": "personas-fisicas",
      "title": "Régimen de Actividades Empresariales y Servicios Profesionales",
      "url": "https://www.sat.gob.mx/portal/public/personas-fisicas/pf-actividades-empresariales-y-profesionales"
    }
  ],
  "total": 23
}
```

### Response fields

| Field | Meaning |
|---|---|
| `country` | Two-letter ISO country code representing Mexico (MX). |
| `observed_at_ms` | Unix timestamp in milliseconds when the regime data was recorded. |
| `total` | Total count of tax regimes returned in the response array. |
| `regimenes[].entity` | Unique SAT entity code assigned to the regime (such as RPFAE612). |
| `regimenes[].slug` | URL-friendly string identifier used in portal paths. |
| `regimenes[].taxpayer_key` | Three-digit numeric code identifying the taxpayer category. |
| `regimenes[].taxpayer_type` | Taxpayer group classification, such as personas-fisicas. |
| `regimenes[].regimen_name` | Official Spanish name of the tax regime. |
| `regimenes[].published` | Boolean flag indicating if the regime page is currently public. |
| `regimenes[].url` | Full public web address to the regime guide on sat.gob.mx. |

### Notes

- The request body and query parameters must be empty.
- All regimes are returned in a single response; no pagination parameters are supported or required.
- Entity codes obtained from `regimenes[].entity` can be used to query detailed content in [sat-gob-mx/regimen](regimen.md) or [sat-gob-mx/material](material.md).
- Data comes from SAT Mexico and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sat-gob-mx/list-regimenes.json`](../../../catalog/models/sat-gob-mx/list-regimenes.json) · Store page: https://www.sandbase.ai/model/sat-gob-mx/list-regimenes
