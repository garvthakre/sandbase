# DIAN Colombia List Press Releases API: pricing, parameters and code examples

`dian-gov/list-press-releases` · data API · DIAN Colombia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dian-colombia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dian-gov%2Flist-press-releases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Tracking recent official announcements, tax deadlines, enforcement actions, and auctions published by DIAN Colombia.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dian-gov%2Flist-press-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dian-gov%2Flist-press-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dian-gov/list-press-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dian-gov/list-press-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dian-gov/list-press-releases", {});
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
	result, err := c.Run(ctx, "dian-gov/list-press-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dian-gov/list-press-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Optional 4-digit year filter (e.g. 2026).  |
| `limit` | number |  | Maximum press releases to return (default 25, max 100).  |
| `query` | string |  | Optional case-insensitive keyword filter matched against title or file name (e.g. subasta, renta, recaudo).  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |

## Details

This API retrieves official press releases published by Colombia's National Directorate of Taxes and Customs (DIAN), sorted newest first. It supports optional filters for keywords and publication year, along with pagination controls. Each record includes the announcement title, publication date, file metadata, and a direct download link.

### Use cases

- Monitoring official tax deadline updates and administrative announcements from DIAN.
- Tracking customs enforcement actions, seizures, and anti-smuggling operations.
- Alerting on newly announced public auctions and asset disposals.
- Archiving official press releases and related downloadable attachments for compliance audits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dian-gov/list-press-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum press releases to return (default 25, max 100). |
| `offset` | number | No | Zero-based pagination offset (default 0). |
| `query` | string | No | Optional case-insensitive keyword filter matched against title or file name (e.g. subasta, renta, recaudo). |
| `year` | number | No | Optional 4-digit year filter (e.g. 2026). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 25,
  "items": [
    {
      "document_url": "https://www.dian.gov.co/Prensa/ComunicadosPrensa/155-Como-medida-preventiva-el-portal-de-Certificado-de-Origen.zip",
      "file_name": "155-Como-medida-preventiva-el-portal-de-Certificado-de-Origen.zip",
      "file_size_bytes": 232259,
      "id": 2770,
      "published_date": "2026-12-28",
      "title": "155 Como medida preventiva el portal de Certificado de Origen",
      "year": 2026
    }
  ],
  "limit": 25,
  "offset": 0,
  "source_url": "https://www.dian.gov.co/Prensa/_api/web/lists/getbytitle('Comunicados%20de%20Prensa')/items?$top=100&$orderby=Id%20desc&$expand=File&$select=Id,Title,A_x00f1...",
  "total": 100
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | The number of press releases returned in the current response page. |
| `items[].document_url` | Direct URL to download the press release file package. |
| `items[].file_name` | Name of the downloadable file associated with the press release. |
| `items[].file_size_bytes` | Size of the downloadable file in bytes. |
| `items[].id` | Unique integer identifier for the press release record. |
| `items[].published_date` | Publication date formatted as YYYY-MM-DD. |
| `items[].title` | Headline title of the press release. |
| `items[].year` | Four-digit publication year as an integer. |
| `limit` | The maximum number of records requested per page. |
| `total` | Total number of matching press release records available. |

### Notes

- Pagination is controlled using `limit` (default 25, maximum 100) and zero-based `offset`.
- The `query` parameter performs case-insensitive matching across both the `title` and `file_name` fields.
- Filter by specific calendar years using the four-digit integer `year` parameter.
- For regulatory acts, resolutions, and decrees rather than press announcements, see [dian-gov/list-normativa](list-normativa.md).
- Data comes from DIAN Colombia and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dian-gov/list-press-releases.json`](../../../catalog/models/dian-gov/list-press-releases.json) · Store page: https://www.sandbase.ai/model/dian-gov/list-press-releases
