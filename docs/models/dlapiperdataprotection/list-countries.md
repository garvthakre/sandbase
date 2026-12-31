# DLA Piper Data Protection Country Directory API: pricing, parameters and code examples

`dlapiperdataprotection/list-countries` · data API · DLA Piper Data Protection · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dla-piper-data-protection.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dlapiperdataprotection%2Flist-countries#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering country slugs and URLs before reading country data protection laws with get_country_law.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dlapiperdataprotection%2Flist-countries#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dlapiperdataprotection%2Flist-countries#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dlapiperdataprotection/list-countries"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dlapiperdataprotection/list-countries', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dlapiperdataprotection/list-countries", {});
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
	result, err := c.Run(ctx, "dlapiperdataprotection/list-countries", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dlapiperdataprotection/list-countries` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum jurisdictions to return (default 50, max 200).  |
| `query` | string |  | Optional case-insensitive filter matched against country name, ISO code, or slug.  |

## Details

List and filter jurisdictions covered in the DLA Piper Data Protection Laws of the World handbook (160+ countries with ISO codes, slugs, and handbook law URLs).

### When to use

Discovering country slugs and URLs before reading country data protection laws with get_country_law.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dlapiperdataprotection/list-countries" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum jurisdictions to return (default 50, max 200). |
| `query` | string | No | Optional case-insensitive filter matched against country name, ISO code, or slug. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 2,
  "items": [
    {
      "code": "GB",
      "law_url": "https://www.dlapiperdataprotection.com/countries/united-kingdom/law.html",
      "name": "United Kingdom",
      "slug": "united-kingdom"
    }
  ],
  "source_url": "https://www.dlapiperdataprotection.com/",
  "total": 2
}
```

### Notes

- Data comes from DLA Piper Data Protection and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dlapiperdataprotection/list-countries.json`](../../../catalog/models/dlapiperdataprotection/list-countries.json) · Store page: https://www.sandbase.ai/model/dlapiperdataprotection/list-countries
