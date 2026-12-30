# Dutch Official Gazette Search Publications API: pricing, parameters and code examples

`officielebekendmakingen-nl/search-publications` · data API · Dutch Official Gazette · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dutch-official-gazette.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=officielebekendmakingen-nl%2Fsearch-publications#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Searching Dutch laws, royal decrees, ministerial orders, parliamentary papers, or municipal notices on officielebekendmakingen.nl.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=officielebekendmakingen-nl%2Fsearch-publications#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=officielebekendmakingen-nl%2Fsearch-publications#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "officielebekendmakingen-nl/search-publications"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('officielebekendmakingen-nl/search-publications', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("officielebekendmakingen-nl/search-publications", {});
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
	result, err := c.Run(ctx, "officielebekendmakingen-nl/search-publications", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/officielebekendmakingen-nl/search-publications` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Optional publication year (jaargang) filter (e.g. 2024).  |
| `limit` | number |  | Maximum number of records to return (default 10).  |
| `query` | string |  | Optional title search keyword (e.g. 'klimaat', 'begroting', 'omgevingsvergunning').  |
| `start` | number |  | 1-based startRecord offset for pagination (default 1).  |
| `publication` | string |  | Optional publication series name filter (e.g. 'Staatsblad', 'Staatscourant', 'Tractatenblad', 'Gemeenteblad', 'Kamerstuk').  |

## Details

This API searches Dutch official government publications such as laws, decrees, municipal notices, and parliamentary documents. It accepts optional filters for keyword, publication series, publication year, and pagination controls, returning matching publication records and metadata.

### Use cases

- Monitor newly published municipal environmental permit notices (omgevingsvergunningen) by keyword.
- Retrieve historical legislation and royal decrees published in the Staatsblad for a specific year.
- Track parliamentary documents (Kamerstukken) related to specific policy areas such as climate or national budget.
- Find formal publications and decisions issued by regional water boards (Waterschapsbladen).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/officielebekendmakingen-nl/search-publications" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of records to return (default 10). |
| `publication` | string | No | Optional publication series name filter (e.g. 'Staatsblad', 'Staatscourant', 'Tractatenblad', 'Gemeenteblad', 'Kamerstuk'). |
| `query` | string | No | Optional title search keyword (e.g. 'klimaat', 'begroting', 'omgevingsvergunning'). |
| `start` | number | No | 1-based startRecord offset for pagination (default 1). |
| `year` | number | No | Optional publication year (jaargang) filter (e.g. 2024). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "abstract_text": "poelen Perdsvelden en Huiskavel",
      "creator": "Nuenen, Gerwen en Nederwetten",
      "document_type": "omgevingsvergunning",
      "identifier": "gmb-2025-384139",
      "modified_at": "2025-09-04",
      "publication_name": "Gemeenteblad",
      "published_at": "2025-09-04",
      "subject": "Ruimte en infrastructuur | Organisatie en beleid",
      "title": "Gemeente Nuenen, Gerwen en Nederwetten, aanvraag omgevingsvergunning ontvangen voor poelen Perdsvelden en Huiskavel, Kerkhoef 12 Nuenen:",
      "url": "https://zoek.officielebekendmakingen.nl/gmb-2025-384139.html"
    }
  ],
  "query_cql": "c.product-area==officielepublicaties",
  "start": 1,
  "total_results": 6870890
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of publication records matching the search criteria. |
| `items[].identifier` | Unique publication identifier string, such as 'gmb-2025-384139'. |
| `items[].title` | Official title or description of the publication. |
| `items[].publication_name` | Name of the gazette or publication series, such as 'Gemeenteblad' or 'Waterschapsblad'. |
| `items[].document_type` | Classification of the publication document, such as 'omgevingsvergunning'. |
| `items[].creator` | Government organization or authority responsible for issuing the document. |
| `items[].published_at` | Date the document was officially published, formatted as YYYY-MM-DD. |
| `items[].url` | Web link to view the complete publication on officielebekendmakingen.nl. |
| `start` | One-based record index used for the starting position of the current page. |
| `total_results` | Total count of records matching the query across all pages. |

### Notes

- Pagination is managed using the 1-based `start` offset parameter and the `limit` count per page (defaults to 10).
- The `publication` parameter accepts specific series names, including 'Staatsblad', 'Staatscourant', 'Tractatenblad', 'Gemeenteblad', and 'Kamerstuk'.
- To retrieve the full content or specific details of an individual record, use the publication identifier with [officielebekendmakingen-nl/get-publication](get-publication.md).
- Data comes from Dutch Official Gazette and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/officielebekendmakingen-nl/search-publications.json`](../../../catalog/models/officielebekendmakingen-nl/search-publications.json) · Store page: https://www.sandbase.ai/model/officielebekendmakingen-nl/search-publications
