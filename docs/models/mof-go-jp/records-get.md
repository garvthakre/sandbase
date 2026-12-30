# Japan MOF sanctions list and JGB yields Records Get API: pricing, parameters and code examples

`mof-go-jp/records-get` · data API · Japan MOF sanctions list and JGB yields · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/japan-mof-sanctions-list-and-jgb-yields.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mof-go-jp%2Frecords-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Re-read one row returned by `records_list` or `search`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mof-go-jp%2Frecords-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mof-go-jp%2Frecords-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mof-go-jp/records-get", "source_record_id": "jp-mof:029-000001"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mof-go-jp/records-get', {'source_record_id': 'jp-mof:029-000001'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mof-go-jp/records-get", {
  "source_record_id": "jp-mof:029-000001"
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
	result, err := c.Run(ctx, "mof-go-jp/records-get", sandbase.Params{
		"source_record_id": "jp-mof:029-000001",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mof-go-jp/records-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `source_record_id` | string | yes | 番号 with or without the jp-mof: / jp-mof-imo: namespace (imo: is accepted as a short form). Full-width digits are folded. Pattern: ^(jp-mof:\|jp-mof-imo:\|imo:)?[0-9０-９]{3}-[0-9０-９]{6}$.  |

## Details

This API retrieves a single sanctions record from the current Japan Ministry of Finance (MOF) publication. It requires a publication-assigned identifier (番号), supplied with or without standard namespace prefixes.

### Use cases

- Fetch the complete details of an entity identified by search results in mof-go-jp/search.
- Re-inspect a specific entry discovered during batch enumeration with mof-go-jp/records-list.
- Check the legal basis and notices associated with a designated individual or entity.
- Verify specific sanctions measures such as asset freezes applied to a targeted record.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mof-go-jp/records-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"source_record_id": "jp-mof:029-000001"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `source_record_id` | string | Yes | 番号 with or without the jp-mof: / jp-mof-imo: namespace (imo: is accepted as a short form). Full-width digits are folded. Pattern: ^(jp-mof:/jp-mof-imo:/imo:)?[0-9０-９]{3}-[0-9０-９]{6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798473766926,
  "record": {
    "addresses": [],
    "birth_dates": [
      {
        "date": "1952-10-07",
        "from": null,
        "kind": "exact",
        "text": "1952/10/7",
        "to": null
      }
    ],
    "birth_places": [
      {
        "language": "ja",
        "text": "レニングラード（現サンクトペテルブルク）（ロシア）"
      }
    ],
    "entity_type": "person",
    "identifiers": [],
    "legal_basis": [
      {
        "amendment_dates": [],
        "kind": "mofa_notice",
        "notice_date": "2022-03-01",
        "notice_number": "1",
        "text": "外務省告示 第1号 2022.3.1"
      }
    ],
    "listed_on": "2022-03-01",
    "listed_on_text": null,
    "measures": [
      "asset_freeze"
    ],
    "names": [
      {
        "language": "en",
        "name": "Vladimir Putin",
        "script": "latin",
        "type": "primary"
      }
    ],
    "nationalities": [],
    "positions": [
      {
        "language": "en",
        "text": "President of the Russian Federation"
      }
    ],
    "primary_name": "Vladimir Putin",
    "programs": [
      {
        "code": 29,
        "label": "ロシア連邦(個人)",
        "label_en": "Russian Federation (individuals)"
      }
    ],
    "publication_id": "20261120",
    "raw": {
      "個人・団体": "個人",
      "出生地（日本語）": "レニングラード（現サンクトペテルブルク）（ロシア）",
      "区分": "29",
      "告示日付": "2022.3.1",
      "告示番号": "1",
      "外務省告示情報": "1 ウラジーミル・プーチンVladimir Putinロシア連邦大統領President of the Russian Federation生年月日：1952 年 10 月 7 日出生地：レニングラード（現サンクトペテルブルク）（ロシア）",
      "役職（日本語）": "ロシア連邦大統領",
      "役職（英語）": "President of the Russian Federation",
      "氏名（日本語）": "ウラジーミル・プーチン",
      "氏名（英語）": "Vladimir Putin",
      "生年月日": "1952/10/7",
      "番号": "029-000001"
    },
    "remarks": null,
    "retrieved_at": "2026-12-28T16:02:46Z",
    "source_id": "029-000001",
    "source_record_id": "jp-mof:029-000001",
    "source_url": "https://www.mof.go.jp/policy/international_policy/gaitame_kawase/gaitame/economic_sanctions/shisantouketsu20261120.csv",
    "titles": [],
    "un_reference": null
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds representing when the API observed or processed the record. |
| `record.source_record_id` | Namespaced unique identifier matching the requested record format, such as jp-mof:029-000001. |
| `record.entity_type` | Classification of the target entity, such as 'person'. |
| `record.primary_name` | Primary name string associated with the entity. |
| `record.names[].name` | Variant or script-specific name representation of the entity. |
| `record.birth_dates[].date` | Standardized birth date in YYYY-MM-DD format. |
| `record.measures[]` | Sanctions measure imposed on the entity, such as 'asset_freeze'. |
| `record.legal_basis[].notice_date` | Publication date of the associated Ministry of Foreign Affairs (MOFA) notice in YYYY-MM-DD format. |
| `record.raw` | Key-value map containing the original source attributes as extracted from the publication CSV. |
| `record.source_url` | Direct URL to the Ministry of Finance CSV file where the record was published. |

### Notes

- The source_record_id supports optional namespaces ('jp-mof:', 'jp-mof-imo:', or 'imo:') and automatically converts full-width digits to standard digits.
- Valid ID patterns follow 3 digits, a hyphen, and 6 digits (for example, '029-000001' or 'jp-mof:029-000001').
- To find valid record IDs by name or keyword, use [mof-go-jp/search](search.md), or browse all current IDs with [mof-go-jp/records-list](records-list.md).
- Data comes from Japan MOF sanctions list and JGB yields and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mof-go-jp/records-get.json`](../../../catalog/models/mof-go-jp/records-get.json) · Store page: https://www.sandbase.ai/model/mof-go-jp/records-get
