# World Bank Projects, Documents & News Search Documents API: pricing, parameters and code examples

`worldbank/search-documents` · data API · World Bank Projects, Documents & News · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/world-bank-projects-documents-news.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=worldbank%2Fsearch-documents#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding World Bank economic research, policy reports, country diagnostics, and downloadable PDF documents.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=worldbank%2Fsearch-documents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=worldbank%2Fsearch-documents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "worldbank/search-documents"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('worldbank/search-documents', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("worldbank/search-documents", {});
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
	result, err := c.Run(ctx, "worldbank/search-documents", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/worldbank/search-documents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of documents to return (default 10).  |
| `query` | string |  | Keyword query (e.g. climate, inflation, agriculture).  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |
| `country` | string |  | Optional country name filter (e.g. Kenya, Brazil).  |
| `doc_type` | string |  | Optional document type filter (e.g. Policy Research Working Paper).  |

## Details

This API searches World Bank Documents & Reports, including policy research papers, project assessments, evaluations, and legal agreements. It accepts optional keyword queries alongside filters for country, document type, and pagination controls. Responses include metadata, themes, publication dates, and direct links to full PDF files.

### Use cases

- Find downloadable PDF research papers and policy briefs on global economic topics.
- Retrieve official loan, grant, and financing agreements associated with specific countries.
- Track country-level diagnostic reports and project evaluations over time.
- Aggregate environmental, social, and economic impact assessments by thematic area.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/worldbank/search-documents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Optional country name filter (e.g. Kenya, Brazil). |
| `doc_type` | string | No | Optional document type filter (e.g. Policy Research Working Paper). |
| `limit` | number | No | Maximum number of documents to return (default 10). |
| `offset` | number | No | Zero-based pagination offset (default 0). |
| `query` | string | No | Keyword query (e.g. climate, inflation, agriculture). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "country": "Ghana",
      "doc_date": "2026-12-30T00:00:00Z",
      "doc_type": "Disbursement Letter",
      "id": "34442276",
      "language": "English",
      "pdf_url": "http://documents.worldbank.org/curated/en/099010125183017477/pdf/P16555715011970af1aaeb123f786589fb4.pdf",
      "theme": "Social Inclusion,Student Assessment,Participation and Civic Engagement,Human Development and Gender,Data Development and Capacity Building,Social Development...",
      "title": "Official Documents- Disbursement and Financial Information Letter for Additional Financing for TF0C6881 and TF0C6868.pdf",
      "url": "http://documents.worldbank.org/curated/en/099010125183017477/P16555715011970af1aaeb123f786589fb4"
    }
  ],
  "source_url": "https://search.worldbank.org/api/v2/wds?format=json&rows=10&os=0",
  "total": 549248
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of document items returned in the current response page. |
| `total` | The total number of documents matching the search criteria across all pages. |
| `source_url` | The underlying query URL used to retrieve the search results. |
| `items[].id` | Unique identifier for the specific World Bank document. |
| `items[].title` | The full title of the document, often including the file extension. |
| `items[].doc_type` | Classification category of the file, such as 'Agreement' or 'Disbursement Letter'. |
| `items[].country` | The primary country associated with the document. |
| `items[].doc_date` | Publication or effective date of the document in ISO 8601 UTC format. |
| `items[].pdf_url` | Direct URL to download the document as a PDF file. |
| `items[].theme` | Comma-separated list of operational and developmental themes covered by the document. |

### Notes

- Results are paginated using the 'limit' parameter (default 10) and the zero-based 'offset' parameter.
- Filter queries by country name using 'country' or target specific publications using 'doc_type' (e.g., 'Policy Research Working Paper').
- To find specific operations associated with these documents, search records using [worldbank/search-projects](search-projects.md).
- Data comes from World Bank Projects, Documents & News and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/worldbank/search-documents.json`](../../../catalog/models/worldbank/search-documents.json) · Store page: https://www.sandbase.ai/model/worldbank/search-documents
