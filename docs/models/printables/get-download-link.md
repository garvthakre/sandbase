# Printables Get Download Link API: pricing, parameters and code examples

`printables/get-download-link` · data API · Printables · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/printables.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=printables%2Fget-download-link#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Only when a caller needs the actual file URL for a specific file listed by get_model (file_type + id).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=printables%2Fget-download-link#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=printables%2Fget-download-link#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "printables/get-download-link", "file_id": "257945", "file_type": "stl", "model_id": "60046"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('printables/get-download-link', {'file_id': '257945', 'file_type': 'stl', 'model_id': '60046'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("printables/get-download-link", {
  "file_id": "257945",
  "file_type": "stl",
  "model_id": "60046"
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
	result, err := c.Run(ctx, "printables/get-download-link", sandbase.Params{
		"file_id": "257945",
		"file_type": "stl",
		"model_id": "60046",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/printables/get-download-link` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `file_id` | string | yes | files[].id from get_model. Pattern: ^[0-9]{1,12}$.  |
| `model_id` | string | yes | Pattern: ^[0-9]{1,12}$.  |
| `file_type` | string | yes | files[].file_type from get_model.  |

## Details

Resolve the download URL of one model file (getDownloadLink). Since 2026-12-08 Printables only issues download links to a browser that passed a Cloudflare Turnstile check, so this returns upstream_blocked (not retryable) with the model page URL for a manual download; not_found still answers an unknown model or file. If Printables lifts the check, it returns the files.printables.com URL, its validity in seconds and the model's download count.

### When to use

Only when a caller needs the actual file URL for a specific file listed by get_model (file_type + id). Expect upstream_blocked while Printables requires Turnstile; point the user to the model page instead. Do not call it to enumerate files.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/printables/get-download-link" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"file_id": "257945", "file_type": "stl", "model_id": "60046"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file_id` | string | Yes | files[].id from get_model. Pattern: ^[0-9]{1,12}$. |
| `file_type` | string | Yes | files[].file_type from get_model. |
| `model_id` | string | Yes | Pattern: ^[0-9]{1,12}$. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "download_count": 3009,
  "download_url": "https://files.printables.com/media/prints/60046/stls/629753_6a66bfad-0c09-41bc-bdf9-8579ffb75e3b/iqos_funnel.stl",
  "file_id": "257945",
  "file_type": "stl",
  "model_id": "60046",
  "observed_at_ms": 1790121116792,
  "ttl_seconds": 86400
}
```

### Notes

- Data comes from Printables and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/printables/get-download-link.json`](../../../catalog/models/printables/get-download-link.json) · Store page: https://www.sandbase.ai/model/printables/get-download-link
