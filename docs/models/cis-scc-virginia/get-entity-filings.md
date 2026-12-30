# Virginia SCC Clerk's Information System Get Entity Filings API: pricing, parameters and code examples

`cis-scc-virginia/get-entity-filings` · data API · Virginia SCC Clerk's Information System · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/virginia-scc-clerk-s-information-system.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cis-scc-virginia%2Fget-entity-filings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To list an entity's filings and their document ids after search_entities or get_entity.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cis-scc-virginia%2Fget-entity-filings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cis-scc-virginia%2Fget-entity-filings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cis-scc-virginia/get-entity-filings", "business_id": "205321"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cis-scc-virginia/get-entity-filings', {'business_id': '205321'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cis-scc-virginia/get-entity-filings", {
  "business_id": "205321"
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
	result, err := c.Run(ctx, "cis-scc-virginia/get-entity-filings", sandbase.Params{
		"business_id": "205321",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cis-scc-virginia/get-entity-filings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of the filing grid, 10 rows per page.  |
| `business_id` | string | yes | The site's internal numeric business id from search_entities. Pattern: ^[0-9]+$.  |

## Details

Returns the business filing history for an entity registered with the Virginia State Corporation Commission, including document types, filing dates, and document image links. It requires the internal numeric business_id, which can be retrieved from initial entity searches. Results also include the entity's public identification number and legal name.

### Use cases

- Auditing corporate amendment history, name changes, or registered agent updates over time.
- Locating document IDs and URLs to download official entity filings from the state registry.
- Verifying effective and received filing dates during corporate due diligence investigations.
- Checking total page counts and microfilm archive numbers for historical public records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cis-scc-virginia/get-entity-filings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"business_id": "205321"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `business_id` | string | Yes | The site's internal numeric business id from search_entities. Pattern: ^[0-9]+$. |
| `page` | number | No | 1-based page of the filing grid, 10 rows per page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "business_id": "205321",
  "entity_id": "F1725607",
  "entity_name": "Capital One Agency Corporation",
  "filings": [
    {
      "amendment_type": null,
      "document_id": "3176695",
      "document_type": "Statement of Change of Registered Office and/or Registered Agent",
      "document_url": "https://cis.scc.virginia.gov/CommonHelper/DocumentStorageLocalFileget?DocumentId=3176695&sourceType=1",
      "effective_date": "2018-01-01",
      "filing_number": "1712080601",
      "microfilm_number": "1801210002",
      "page_count": 871,
      "received_date": "2018-01-01",
      "source": "In-House",
      "status": "Approved"
    }
  ],
  "observed_at_ms": 1798473580542,
  "page": 1,
  "source_url": "https://cis.scc.virginia.gov/EntitySearch/BusinessFilings",
  "total_pages": 1,
  "total_records": 5
}
```

### Response fields

| Field | Meaning |
|---|---|
| `business_id` | The internal numeric identifier of the business entity as a numeric string. |
| `entity_id` | The public Virginia SCC entity identification number. |
| `entity_name` | The full legal name of the entity associated with the filing history. |
| `filings[].document_type` | The title or category of the filing submitted to the commission. |
| `filings[].filing_number` | The unique numerical identifier assigned to the specific filing record. |
| `filings[].effective_date` | The date the filing went into legal effect, formatted as YYYY-MM-DD. |
| `filings[].document_url` | The URL pointing to the document image on the SCC storage portal, which requires a consent session to download. |
| `filings[].page_count` | The total number of pages in the filed document, or null if unrecorded. |
| `total_records` | The total count of filing records available across all pages for the entity. |

### Notes

- Obtain the required `business_id` using [cis-scc-virginia/search-entities](search-entities.md) or [cis-scc-virginia/get-entity](get-entity.md).
- Results are paginated at 10 records per page using the 1-based `page` parameter.
- An invalid or unrecognized `business_id` returns a not_found error status.
- The `page_count` field returns null for older filings where the state repository marks the count as N/A.
- Data comes from Virginia SCC Clerk's Information System and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cis-scc-virginia/get-entity-filings.json`](../../../catalog/models/cis-scc-virginia/get-entity-filings.json) · Store page: https://www.sandbase.ai/model/cis-scc-virginia/get-entity-filings
