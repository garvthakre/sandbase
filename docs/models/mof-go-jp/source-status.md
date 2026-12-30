# Japan MOF sanctions list and JGB yields Source Status API: pricing, parameters and code examples

`mof-go-jp/source-status` · data API · Japan MOF sanctions list and JGB yields · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/japan-mof-sanctions-list-and-jgb-yields.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mof-go-jp%2Fsource-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before a full `records_list` sweep, or to decide whether a stored snapshot is stale: compare `publication_id` and `content_hash`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mof-go-jp%2Fsource-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mof-go-jp%2Fsource-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mof-go-jp/source-status"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mof-go-jp/source-status', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mof-go-jp/source-status", {});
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
	result, err := c.Run(ctx, "mof-go-jp/source-status", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mof-go-jp/source-status` with the body above minus `model`.

## Details

This endpoint provides metadata and version verification details for the latest Japan Ministry of Finance (MOF) sanctions files. It returns file URLs, HTTP headers, computed SHA-256 hashes, record counts, and active sanction program definitions extracted from the official publication. The endpoint requires no input parameters.

### Use cases

- Verify if local sanctions datasets are outdated by comparing publication_id and content_hash values.
- Decide whether to trigger a full dataset sync using [mof-go-jp/records-list](records-list.md).
- Track file sizes and HTTP ETags of official asset freeze and vessel CSV/XLSX files.
- Retrieve current Japanese and English sanction program labels alongside their active entry counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mof-go-jp/source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_hash": "sha256:eb3de7654cb1c5b057f2866580d1849911045e0318a8550d44285aca94d96863",
  "files": {
    "asset_freeze_csv": {
      "etag": "\"3294f3-6609c850313c0\"",
      "last_modified": "Thu, 19 Nov 2026 08:00:23 GMT",
      "publication_id": "20261120",
      "record_count": 2896,
      "sha256": "eb3de7654cb1c5b057f2866580d1849911045e0318a8550d44285aca94d96863",
      "size_bytes": 3314928,
      "url": "https://www.mof.go.jp/policy/international_policy/gaitame_kawase/gaitame/economic_sanctions/shisantouketsu20261120.csv"
    },
    "asset_freeze_xlsx": {
      "etag": "\"ff81f-6609c84f3d180\"",
      "last_modified": "Thu, 19 Nov 2026 08:00:22 GMT",
      "publication_id": "20261120",
      "record_count": null,
      "sha256": "7b28f548ed005c74e30befb3b7748df3407ec667539b906f94453b2d9c2e544f",
      "size_bytes": 1046559,
      "url": "https://www.mof.go.jp/policy/international_policy/gaitame_kawase/gaitame/economic_sanctions/shisantouketsu20261120.xlsx"
    },
    "vessels_csv": {
      "etag": "\"4f6-65cd763e164c6\"",
      "last_modified": "Fri, 02 Oct 2026 08:33:43 GMT",
      "publication_id": "20261002",
      "record_count": 35,
      "sha256": "8658b16a6df7e94df5d58abac19329ceda6b852303eff09706bdf4bc39a15d0f",
      "size_bytes": 1267,
      "url": "https://www.mof.go.jp/policy/international_policy/gaitame_kawase/gaitame/economic_sanctions/ekimukisei_IMOnumber_20261002.csv"
    }
  },
  "list_page": {
    "etag": "\"a547-6609c8479bf80\"",
    "last_modified": "Thu, 19 Nov 2026 08:00:14 GMT",
    "url": "https://www.mof.go.jp/policy/international_policy/gaitame_kawase/gaitame/economic_sanctions/list.html"
  },
  "observed_at_ms": 1798473773137,
  "programs": [
    {
      "code": 1,
      "label": "ミロシェビッチ前ユーゴ大統領関係者",
      "label_en": "Associates of former Yugoslav President Milosevic",
      "lifted": false,
      "record_count": 10
    }
  ],
  "publication_id": "20261120",
  "published_at": "2026-11-20",
  "record_count": 2896,
  "retrieved_at": "2026-12-28T16:02:46Z"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `content_hash` | The SHA-256 digest of the primary consolidated asset freeze CSV content, prefixed with 'sha256:'. |
| `publication_id` | Identifier representing the publication date of the sanctions list in YYYYMMDD format. |
| `published_at` | Publication date of the latest sanctions release in ISO 8601 YYYY-MM-DD format. |
| `record_count` | Total number of records contained in the latest consolidated asset freeze file. |
| `files.asset_freeze_csv.size_bytes` | File size of the official asset freeze CSV document in bytes. |
| `files.asset_freeze_csv.url` | Direct URL pointing to the official asset freeze CSV file on the Ministry of Finance website. |
| `files.vessels_csv.record_count` | Total count of sanctioned vessel entries listed in the vessel IMO number CSV. |
| `programs[].code` | Integer identifier assigned to the specific sanction program. |
| `programs[].label_en` | English descriptive title of the sanction program category. |
| `programs[].lifted` | Boolean flag indicating whether sanctions under this program have been rescinded. |

### Notes

- Requests require an empty JSON object as the payload; no query or body parameters are accepted.
- The response aggregates metadata across three source files (asset freeze CSV/XLSX and vessels CSV), totaling around 4.5 MB on the publisher side.
- To retrieve individual sanctions entries after confirming an update, use [mof-go-jp/records-list](records-list.md) or [mof-go-jp/records-get](records-get.md).
- Data comes from Japan MOF sanctions list and JGB yields and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mof-go-jp/source-status.json`](../../../catalog/models/mof-go-jp/source-status.json) · Store page: https://www.sandbase.ai/model/mof-go-jp/source-status
