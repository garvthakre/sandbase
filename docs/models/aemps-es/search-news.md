# AEMPS News and Safety Alerts API: pricing, parameters and code examples

`aemps-es/search-news` · data API · AEMPS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aemps.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aemps-es%2Fsearch-news#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding recent AEMPS safety alerts, pharmacovigilance bulletins, and regulatory announcements in Spain.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aemps-es%2Fsearch-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aemps-es%2Fsearch-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aemps-es/search-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aemps-es/search-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aemps-es/search-news", {});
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
	result, err := c.Run(ctx, "aemps-es/search-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aemps-es/search-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `limit` | number |  | Maximum number of posts to return (default 10).  |
| `query` | string |  | Optional search keyword (e.g. 'vacuna', 'seguridad').  |

## Details

This API retrieves official news, safety bulletins, and regulatory notes published by the Spanish Agency of Medicines and Medical Devices (AEMPS). It accepts an optional keyword search query along with standard pagination controls.

### Use cases

- Track product recalls and safety defect notifications for medicines and medical devices in Spain.
- Monitor official pharmacovigilance reports and joint clinical evaluation notes.
- Search historical regulatory announcements using Spanish medical and safety keywords.
- Ingest an automated feed of AEMPS regulatory updates into healthcare compliance software.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aemps-es/search-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of posts to return (default 10). |
| `page` | number | No | 1-based page number (default 1). |
| `query` | string | No | Optional search keyword (e.g. 'vacuna', 'seguridad'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "excerpt": "Generar PDF Fecha de publicación: 28 de diciembre de 2026 Categoría: medicamentos de uso humano, medicamentos ilegales Referencia: ICM (MI), 07/2026 El produ...",
      "id": 46967,
      "modified_at": "2026-12-28T11:31:02",
      "published_at": "2026-12-28T11:31:02",
      "slug": "la-aemps-retira-el-producto-viltalfer-por-contener-tadalafilo-y-sildenafilo-y-no-declararlo",
      "title": "La AEMPS retira el producto Viltalfer por contener tadalafilo y sildenafilo y no declararlo",
      "url": "https://www.aemps.gob.es/informa/la-aemps-retira-el-producto-viltalfer-por-contener-tadalafilo-y-sildenafilo-y-no-declararlo/"
    }
  ],
  "page": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of regulatory announcements and news articles matching the request criteria. |
| `items[].id` | Unique integer identifier for the publication. |
| `items[].title` | Headline of the AEMPS bulletin or news release. |
| `items[].excerpt` | Plain-text summary snippet containing initial publication details, category tags, and reference numbers. |
| `items[].published_at` | Publication date and time formatted as an ISO 8601 string. |
| `items[].modified_at` | Timestamp of the last modification formatted as an ISO 8601 string. |
| `items[].slug` | URL-friendly string identifier generated from the post title. |
| `items[].url` | Full web address to the complete notice on the official AEMPS portal. |
| `page` | Current 1-based page index of the returned result set. |

### Notes

- Results are paginated using 1-based indexing with the `page` parameter, returning 10 items per page by default via `limit`.
- The `query` parameter filters records using Spanish keywords, such as 'seguridad' or 'retirada'.
- If a safety notice concerns a specific pharmaceutical drug, you can cross-reference product details using [aemps-es/search-medicines](search-medicines.md) or [aemps-es/get-medicine](get-medicine.md).
- Data comes from AEMPS and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aemps-es/search-news.json`](../../../catalog/models/aemps-es/search-news.json) · Store page: https://www.sandbase.ai/model/aemps-es/search-news
