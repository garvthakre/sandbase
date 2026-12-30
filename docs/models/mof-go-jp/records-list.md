# Japan MOF sanctions list and JGB yields Records List API: pricing, parameters and code examples

`mof-go-jp/records-list` · data API · Japan MOF sanctions list and JGB yields · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/japan-mof-sanctions-list-and-jgb-yields.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mof-go-jp%2Frecords-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Collect the whole list (default 100 rows per page, about 2,900 rows in the asset-freeze file) or one 区分 of it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mof-go-jp%2Frecords-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mof-go-jp%2Frecords-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mof-go-jp/records-list"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mof-go-jp/records-list', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mof-go-jp/records-list", {});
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
	result, err := c.Run(ctx, "mof-go-jp/records-list", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mof-go-jp/records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `file` | string |  | asset_freeze = shisantouketsu{date}.csv (persons and organizations); vessels = ekimukisei_IMOnumber_{date}.csv (ships under the service-transaction restriction, identified by IMO number only).  |
| `kubun` | number |  | 区分 (program number) to keep, e.g. 29 = ロシア連邦(個人). Unknown numbers return an empty page.  |
| `cursor` | string |  | `next_cursor` of the previous page. Carries the pinned publication, content hash, file, filters and offset; the other inputs are ignored when it is given.  |
| `page_size` | number |  | Page size.  |
| `entity_type` | string |  | Keep only 個人 (person) or 団体 (organization). Not applicable to the vessel file.  |

## Details

This API retrieves paginated records from Japan's Ministry of Finance sanctions lists, including asset freezes and restricted service-transaction vessels. Requests accept pagination controls and optional filters for program classification, entity type, and file target. It pins pagination to a specific publication release to prevent mixing updates across pages.

### Use cases

- Exporting the full asset-freeze sanctions registry for internal compliance screening databases.
- Listing all designated individuals or organizations under a specific sanctions program code.
- Downloading restricted maritime vessel records using the vessels file filter.
- Running scheduled incremental syncs across the complete sanctions list using cursor pagination.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mof-go-jp/records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` of the previous page. Carries the pinned publication, content hash, file, filters and offset; the other inputs are ignored when it is given. |
| `entity_type` | string | No | Keep only 個人 (person) or 団体 (organization). Not applicable to the vessel file. |
| `file` | string | No | asset_freeze = shisantouketsu{date}.csv (persons and organizations); vessels = ekimukisei_IMOnumber_{date}.csv (ships under the service-transaction restriction, identified by IMO number only). |
| `kubun` | number | No | 区分 (program number) to keep, e.g. 29 = ロシア連邦(個人). Unknown numbers return an empty page. |
| `page_size` | number | No | Page size. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_hash": "sha256:eb3de7654cb1c5b057f2866580d1849911045e0318a8550d44285aca94d96863",
  "etag": "\"3294f3-6609c8530da80\"",
  "file": "asset_freeze",
  "next_cursor": "eyJ2IjoxLCJwIjoiMjAyNjExMjAiLCJoIjoiZWIzZGU3NjU0Y2IxYzViMDU3ZjI4NjY1ODBkMTg0OTkxMTA0NWUwMzE4YTg1NTBkNDQyODVhY2E5NGQ5Njg2MyIsImYiOiJhc3NldF9mcmVlemUiLCJvIjoxM...",
  "observed_at_ms": 1798473766079,
  "offset": 0,
  "publication_id": "20261120",
  "records": [
    {
      "addresses": [],
      "birth_dates": [
        {
          "date": "1941-08-20",
          "from": null,
          "kind": "exact",
          "text": "1941/8/20",
          "to": null
        }
      ],
      "birth_places": [
        {
          "language": "en",
          "text": "Pozarevac, Republic of Serbia"
        }
      ],
      "entity_type": "person",
      "identifiers": [],
      "legal_basis": [
        {
          "amendment_dates": [],
          "kind": "mofa_notice",
          "notice_date": "2002-03-01",
          "notice_number": "1",
          "text": "外務省告示 第1号 2002.3.1"
        }
      ],
      "listed_on": "2002-03-01",
      "listed_on_text": null,
      "measures": [
        "asset_freeze"
      ],
      "names": [
        {
          "language": "en",
          "name": "Milosevic Slobodan",
          "script": "latin",
          "type": "primary"
        }
      ],
      "nationalities": [],
      "positions": [],
      "primary_name": "Milosevic Slobodan",
      "programs": [
        {
          "code": 1,
          "label": "ミロシェビッチ前ユーゴ大統領関係者",
          "label_en": "Associates of former Yugoslav President Milosevic"
        }
      ],
      "publication_id": "20261120",
      "raw": {
        "その他の情報": "ユーゴースラヴィア連邦共和国前大統領 Former President of the Federal Republic of Yugoslavia",
        "個人・団体": "個人",
        "出生地（日本語）": "セルビア共和国ポジャレヴァッツ",
        "出生地（英語）": "Pozarevac, Republic of Serbia",
        "区分": "1",
        "告示日付": "2002.3.1",
        "告示番号": "1",
        "外務省告示情報": "１．ミロシヴィッチ・スロボダン Milosevic Slobodan ユーゴースラヴィア連邦共和国前大統領 Former President of the Federal Republic of Yugoslavia １９４１年８月２０日セルビア共和国ポジャレヴァッツ生 Born at Pozarevac,Rep...",
        "氏名（日本語）": "ミロシェヴィッチ・スロボダン",
        "氏名（英語）": "Milosevic Slobodan",
        "生年月日": "1941/8/20",
        "番号": "001-000001"
      },
      "remarks": "ユーゴースラヴィア連邦共和国前大統領 Former President of the Federal Republic of Yugoslavia",
      "retrieved_at": "2026-12-28T16:02:46Z",
      "source_id": "001-000001",
      "source_record_id": "jp-mof:001-000001",
      "source_url": "https://www.mof.go.jp/policy/international_policy/gaitame_kawase/gaitame/economic_sanctions/shisantouketsu20261120.csv",
      "titles": [],
      "un_reference": null
    }
  ],
  "retrieved_at": "2026-12-28T16:02:46Z",
  "source_url": "https://www.mof.go.jp/policy/international_policy/gaitame_kawase/gaitame/economic_sanctions/shisantouketsu20261120.csv",
  "total": 2896
}
```

### Response fields

| Field | Meaning |
|---|---|
| `content_hash` | The SHA-256 hash of the specific source publication file currently being read. |
| `next_cursor` | Opaque pagination token that encodes the pinned publication ID, content hash, active filters, and row offset for the next page. |
| `records[].source_id` | The official designation identifier assigned to the entity in the source publication. |
| `records[].entity_type` | The entity classification, such as person or organization. |
| `records[].primary_name` | The primary display name of the designated entity, typically in Latin script. |
| `records[].names[].name` | An alternate or localized name variant recorded for the entity in English or Japanese. |
| `records[].birth_dates[].date` | The birth date of the person in ISO 8601 YYYY-MM-DD or partial YYYY format. |
| `records[].programs[].code` | The numeric program classification code (区分) associated with the sanctions measure. |
| `records[].legal_basis[].notice_date` | The publication date of the Ministry of Foreign Affairs notice establishing the measure, formatted as YYYY-MM-DD. |
| `records[].raw` | Key-value mapping of the original Japanese CSV column headers and their unmodified values. |

### Notes

- When providing a `cursor`, all other request parameters are ignored because the cursor already carries the publication version, filters, and offset.
- If the source publication updates or changes content hash mid-traversal, subsequent cursor calls fail with `publication_changed`, requiring a restart without a cursor.
- To retrieve a single record by its designation number rather than paginating, use [mof-go-jp/records-get](records-get.md), or use [mof-go-jp/search](search.md) to query by name.
- Data comes from Japan MOF sanctions list and JGB yields and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mof-go-jp/records-list.json`](../../../catalog/models/mof-go-jp/records-list.json) · Store page: https://www.sandbase.ai/model/mof-go-jp/records-list
