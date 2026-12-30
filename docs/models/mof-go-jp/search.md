# Japan MOF sanctions list and JGB yields Search API: pricing, parameters and code examples

`mof-go-jp/search` · data API · Japan MOF sanctions list and JGB yields · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/japan-mof-sanctions-list-and-jgb-yields.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mof-go-jp%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find whether a person or organization appears on the Japanese list by name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mof-go-jp%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mof-go-jp%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mof-go-jp/search", "q": "Milosevic"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mof-go-jp/search', {'q': 'Milosevic'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mof-go-jp/search", {
  "q": "Milosevic"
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
	result, err := c.Run(ctx, "mof-go-jp/search", sandbase.Params{
		"q": "Milosevic",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mof-go-jp/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Name fragment, Latin or Japanese.  |
| `kubun` | number |  | Restrict to one 区分.  |
| `limit` | number |  | Limit.  |
| `entity_type` | string |  | Entity type.  |

## Details

This API searches Japan's Ministry of Finance asset-freeze sanctions list using case-insensitive, width-folded substring matching across Latin and Japanese name fields. It accepts a search query string along with optional filters for entity type, category code, and result limits. It returns matching designated individuals and entities along with their legal basis, sanctions programs, and raw registry entries.

### Use cases

- Screen customer or vendor names against Japan's Ministry of Finance asset-freeze lists.
- Retrieve official Japanese Ministry of Foreign Affairs notice numbers and dates for sanctioned entities.
- Extract Romanized and Japanese script name variants associated with designated persons.
- Filter sanctions search results specifically for individual persons versus corporate entities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mof-go-jp/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "Milosevic"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `entity_type` | string | No | Entity type. |
| `kubun` | number | No | Restrict to one 区分. |
| `limit` | number | No | Limit. |
| `q` | string | Yes | Name fragment, Latin or Japanese. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798473768122,
  "publication_id": "20261120",
  "q": "Milosevic",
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
      "retrieved_at": "2026-12-28T16:02:48Z",
      "source_id": "001-000001",
      "source_record_id": "jp-mof:001-000001",
      "source_url": "https://www.mof.go.jp/policy/international_policy/gaitame_kawase/gaitame/economic_sanctions/shisantouketsu20261120.csv",
      "titles": [],
      "un_reference": null
    }
  ],
  "retrieved_at": "2026-12-28T16:02:48Z",
  "source_url": "https://www.mof.go.jp/policy/international_policy/gaitame_kawase/gaitame/economic_sanctions/shisantouketsu20261120.csv",
  "total_matches": 5
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the list data was retrieved. |
| `publication_id` | Publication identifier or release date of the underlying Ministry of Finance list. |
| `q` | The search query substring evaluated against the sanctions list. |
| `records[].entity_type` | The classification of the designated target, such as person or entity. |
| `records[].primary_name` | Canonical display name of the designated record. |
| `records[].names[]` | Array of Romanized and Japanese script name variants, indicating language, script type, and name classification. |
| `records[].legal_basis[]` | Array of legal grounds, including notice dates, notice numbers, and legal notice excerpts. |
| `records[].programs[]` | Sanctions programs associated with the record, including numeric codes and multilingual program labels. |
| `records[].source_url` | Direct URL to the Ministry of Finance source CSV file containing the record. |
| `records[].raw` | Key-value map containing the unparsed column names and cell values from the source CSV file. |

### Notes

- Search parameter `q` matches substrings across all name columns, automatically normalizing case and character width across Latin and Japanese scripts.
- Results can be narrowed using `entity_type` (e.g., 'person') and `kubun` category numbers, with response counts bounded by `limit`.
- Query matches or omissions represent raw data findings and do not constitute formal compliance determinations.
- To retrieve specific records directly by identifier without performing substring search, use [mof-go-jp/records-get](records-get.md).
- Data comes from Japan MOF sanctions list and JGB yields and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mof-go-jp/search.json`](../../../catalog/models/mof-go-jp/search.json) · Store page: https://www.sandbase.ai/model/mof-go-jp/search
