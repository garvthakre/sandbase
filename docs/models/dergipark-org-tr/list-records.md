# DergiPark Journal Articles API: pricing, parameters and code examples

`dergipark-org-tr/list-records` · data API · DergiPark · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dergipark.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dergipark-org-tr%2Flist-records#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Listing Turkish academic journal articles by date range or journal set with OAI-PMH resumptionToken pagination.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dergipark-org-tr%2Flist-records#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dergipark-org-tr%2Flist-records#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dergipark-org-tr/list-records"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dergipark-org-tr/list-records', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dergipark-org-tr/list-records", {});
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
	result, err := c.Run(ctx, "dergipark-org-tr/list-records", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dergipark-org-tr/list-records` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `set` | string |  | Optional DergiPark journal setSpec code.  |
| `from` | string |  | Optional lower-bound datestamp (YYYY-MM-DD).  |
| `limit` | number |  | Maximum records to return from the page (default 20, max 100).  |
| `until` | string |  | Optional upper-bound datestamp (YYYY-MM-DD).  |
| `continuation` | string |  | OAI-PMH resumptionToken from a previous page.  |

## Details

This API retrieves Dublin Core metadata records for academic articles published on DergiPark. It accepts optional filtering by journal set specification code, lower and upper date bounds, and page size limits. Results contain bibliographic details such as titles, authors, publication dates, journal sources, and persistent identifiers.

### Use cases

- Harvesting metadata for articles published across Turkish academic journals within a specific date range.
- Syncing article catalogs for a specific journal using its unique setSpec code.
- Building bibliographic indexes with direct links to DergiPark full-text landing pages and external identifiers.
- Tracking newly deposited or updated academic records across the DergiPark repository.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dergipark-org-tr/list-records" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | OAI-PMH resumptionToken from a previous page. |
| `from` | string | No | Optional lower-bound datestamp (YYYY-MM-DD). |
| `limit` | number | No | Maximum records to return from the page (default 20, max 100). |
| `set` | string | No | Optional DergiPark journal setSpec code. |
| `until` | string | No | Optional upper-bound datestamp (YYYY-MM-DD). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complete_list_size": null,
  "continuation": "eyJwYXJhbXMiOnsidmVyYiI6Ikxpc3RSZWNvcmRzIiwibWV0YWRhdGFQcmVmaXgiOiJvYWlfZGMiLCJmcm9tIjpudWxsLCJ1bnRpbCI6bnVsbCwic2V0IjpudWxsLCJpZGVudGlmaWVyIjpudWxsfSwibGFzd...",
  "items": [
    {
      "article_id": "10",
      "creators": [
        "Memiş, Emel"
      ],
      "dates": [
        "2012-12-25"
      ],
      "datestamp": "2026-05-13",
      "deleted": false,
      "descriptions": [
        "Bu yazıda Türkiye İstatistik Kurumu’nun, ilk kez 2006 yılında uyguladığı ulusal kapsamlı ve uluslararası karşılaştırılabilir nitelikteki zaman kullanım anket..."
      ],
      "doi": null,
      "formats": [],
      "identifier": "oai:dergipark.org.tr:article/10",
      "identifiers": [
        "https://dergipark.org.tr/en/pub/mulkiye/article/10"
      ],
      "languages": [
        "tr"
      ],
      "publishers": [
        "Mülkiyeliler Birliği Genel Merkezi"
      ],
      "relations": [
        "https://dergipark.org.tr/en/pub/mulkiye"
      ],
      "rights": [],
      "sets": [],
      "sources": [
        "Mülkiye Dergisi, Vol. 36 No. 4"
      ],
      "subjects": [],
      "title": "İktisadi Analizde Zaman Cetvellerinin Kullanılması: 2006 Türkiye Zaman Kullanım Anket Verisi Üzerine Bir Değerlendirme",
      "titles": [
        "İktisadi Analizde Zaman Cetvellerinin Kullanılması: 2006 Türkiye Zaman Kullanım Anket Verisi Üzerine Bir Değerlendirme"
      ],
      "types": [
        "info:eu-repo/semantics/article"
      ],
      "url": "https://dergipark.org.tr/en/pub/mulkiye/article/10"
    }
  ],
  "source_url": "https://dergipark.org.tr/api/public/oai/?verb=ListRecords&metadataPrefix=oai_dc"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | The OAI-PMH resumption token string used to retrieve the next page of records. |
| `items[].article_id` | The internal numeric identifier assigned to the article on DergiPark. |
| `items[].title` | The primary title of the academic article. |
| `items[].creators[]` | An author or contributor name attributed to the article. |
| `items[].dates[]` | Publication or release dates formatted as YYYY-MM-DD. |
| `items[].datestamp` | The OAI-PMH record modification or ingestion date in YYYY-MM-DD format. |
| `items[].identifiers[]` | Uniform Resource Identifiers and persistent web links associated with the publication. |
| `items[].sources[]` | Bibliographic citation strings listing journal title, volume, and issue numbers. |
| `items[].languages[]` | ISO language codes representing the languages of the article text. |
| `items[].url` | The direct web URL to the article page on DergiPark. |

### Notes

- Date filters `from` and `until` accept datestamps formatted as `YYYY-MM-DD`.
- The `limit` parameter supports values up to a maximum of 100 records per request, with a default of 20.
- To paginate through the entire dataset, pass the returned `continuation` token into the subsequent request's `continuation` parameter.
- Journal set codes for the `set` filter can be found using [dergipark-org-tr/list-sets](list-sets.md), and individual articles can be fetched directly via [dergipark-org-tr/get-record](get-record.md).
- Data comes from DergiPark and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dergipark-org-tr/list-records.json`](../../../catalog/models/dergipark-org-tr/list-records.json) · Store page: https://www.sandbase.ai/model/dergipark-org-tr/list-records
