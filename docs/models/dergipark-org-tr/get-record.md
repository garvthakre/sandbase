# DergiPark Article Details API: pricing, parameters and code examples

`dergipark-org-tr/get-record` · data API · DergiPark · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dergipark.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dergipark-org-tr%2Fget-record#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Fetching title, multilingual abstracts, authors, DOI, and journal source for a specific DergiPark article.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dergipark-org-tr%2Fget-record#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dergipark-org-tr%2Fget-record#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dergipark-org-tr/get-record", "identifier": "oai:dergipark.org.tr:record/1892195"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dergipark-org-tr/get-record', {'identifier': 'oai:dergipark.org.tr:record/1892195'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dergipark-org-tr/get-record", {
  "identifier": "oai:dergipark.org.tr:record/1892195"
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
	result, err := c.Run(ctx, "dergipark-org-tr/get-record", sandbase.Params{
		"identifier": "oai:dergipark.org.tr:record/1892195",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dergipark-org-tr/get-record` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `identifier` | string | yes | DergiPark OAI identifier (oai:dergipark.org.tr:article/1892195), numeric article ID (1892195), or DergiPark article URL.  |

## Details

This API retrieves full Dublin Core metadata for a single academic record published on DergiPark. It accepts an article identifier as a numeric ID, an OAI identifier URI, or a direct DergiPark article URL. The returned payload contains detailed publication data including titles, abstracts, authors, DOIs, and journal relation links.

### Use cases

- Retrieving multilingual titles and abstracts for a specific DergiPark article.
- Looking up DOI and external resolver links associated with an article ID.
- Extracting author lists and academic affiliations for indexing or citation generation.
- Fetching source journal names, volume numbers, and issue URLs for bibliography management.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dergipark-org-tr/get-record" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"identifier": "oai:dergipark.org.tr:record/1892195"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `identifier` | string | Yes | DergiPark OAI identifier (oai:dergipark.org.tr:article/1892195), numeric article ID (1892195), or DergiPark article URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "record": {
    "article_id": "1892195",
    "creators": [
      "Çevik, Kutlu"
    ],
    "dates": [
      "2026-12-02"
    ],
    "datestamp": "2026-12-23",
    "deleted": false,
    "descriptions": [
      "Encapsulation applications are carried out to increase the stability of vegetable oils. There are various variables in the encapsulation process. In this stu..."
    ],
    "doi": "https://doi.org/10.54365/adyumbd.1892195",
    "formats": [
      "application/pdf"
    ],
    "identifier": "oai:dergipark.org.tr:record/1892195",
    "identifiers": [
      "https://dergipark.org.tr/en/pub/adyumbd/article/1892195"
    ],
    "languages": [
      "tr"
    ],
    "publishers": [
      "Adıyaman Üniversitesi"
    ],
    "relations": [
      "https://dergipark.org.tr/en/pub/adyumbd"
    ],
    "rights": [],
    "sets": [
      "adyumbd"
    ],
    "sources": [
      "Adıyaman Üniversitesi Mühendislik Bilimleri Dergisi, Vol. 13 No. 1"
    ],
    "subjects": [
      "Food Engineering"
    ],
    "title": "The Effect of Oil Content on Encapsulation of Safflower Seed Oil by Freeze Drying Method",
    "titles": [
      "The Effect of Oil Content on Encapsulation of Safflower Seed Oil by Freeze Drying Method"
    ],
    "types": [
      "info:eu-repo/semantics/article"
    ],
    "url": "https://dergipark.org.tr/en/pub/adyumbd/article/1892195"
  },
  "source_url": "https://dergipark.org.tr/api/public/oai/?verb=GetRecord&identifier=oai%3Adergipark.org.tr%3Aarticle%2F1892195&metadataPrefix=oai_dc"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `record.article_id` | The numeric unique identifier assigned to the article by DergiPark as a string. |
| `record.title` | The primary title of the article. |
| `record.titles[]` | All variations of the article title across different languages. |
| `record.creators[]` | Author names formatted as 'Lastname, Firstname'. |
| `record.descriptions[]` | Abstract text entries for the article, typically provided in multiple languages. |
| `record.doi` | The full Digital Object Identifier URL assigned to the article. |
| `record.identifiers[]` | Array of unique identifier URLs, including direct article links, DOIs, and persistent identifiers. |
| `record.subjects[]` | Subject categories, keywords, and field classifications associated with the article. |
| `record.relations[]` | URLs linking to the journal's homepage, archive, or the specific published issue. |
| `source_url` | The upstream OAI-PMH endpoint URL used to retrieve the Dublin Core record. |

### Notes

- The identifier parameter accepts three distinct formats: a raw numeric ID (e.g., '1892195'), an OAI URI (e.g., 'oai:dergipark.org.tr:record/1892195'), or a DergiPark article web URL.
- To discover collection sets and journals to query, use [dergipark-org-tr/list-sets](list-sets.md).
- To retrieve multiple records in bulk instead of fetching individual articles, use [dergipark-org-tr/list-records](list-records.md).
- Data comes from DergiPark and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dergipark-org-tr/get-record.json`](../../../catalog/models/dergipark-org-tr/get-record.json) · Store page: https://www.sandbase.ai/model/dergipark-org-tr/get-record
