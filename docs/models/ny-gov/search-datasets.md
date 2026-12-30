# New York State Open Data (data.ny.gov) Search Datasets API: pricing, parameters and code examples

`ny-gov/search-datasets` · data API · New York State Open Data (data.ny.gov) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/new-york-state-open-data-data-ny-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ny-gov%2Fsearch-datasets#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding New York State public datasets and their 4x4 Socrata identifiers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ny-gov%2Fsearch-datasets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ny-gov%2Fsearch-datasets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ny-gov/search-datasets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ny-gov/search-datasets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ny-gov/search-datasets", {});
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
	result, err := c.Run(ctx, "ny-gov/search-datasets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ny-gov/search-datasets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tag` | string |  | Filter by dataset tag.  |
| `limit` | number |  | Maximum datasets per page (default 20, max 100).  |
| `query` | string |  | Free-text search query (e.g. lottery, transit, health).  |
| `offset` | number |  | Zero-based result offset (default 0).  |
| `category` | string |  | Filter by portal category (e.g. Government & Finance, Transportation).  |
| `continuation` | string |  | Opaque offset cursor from a previous page.  |

## Details

This API searches the data.ny.gov open data catalog and returns matching public datasets with metadata and schema previews. It accepts optional filters including text queries, portal categories, and tags, along with pagination parameters. All request parameters are optional, allowing broad catalog browsing or targeted searches.

### Use cases

- Discover public datasets and retrieve their 4x4 Socrata identifiers for downstream querying.
- Filter New York State open data assets by domain category like Transportation or Government & Finance.
- Identify available columns within a dataset before fetching its complete data payload.
- Monitor recently updated state government datasets using keyword or tag filters.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ny-gov/search-datasets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Filter by portal category (e.g. Government & Finance, Transportation). |
| `continuation` | string | No | Opaque offset cursor from a previous page. |
| `limit` | number | No | Maximum datasets per page (default 20, max 100). |
| `offset` | number | No | Zero-based result offset (default 0). |
| `query` | string | No | Free-text search query (e.g. lottery, transit, health). |
| `tag` | string | No | Filter by dataset tag. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "api_url": "https://data.ny.gov/resource/kwxv-fwze.json",
      "attribution": "New York State Gaming Commission",
      "category": "Government & Finance",
      "columns": [
        "winning_numbers"
      ],
      "description": "Go to http://on.ny.gov/1xRIvPz on the New York Lottery website for past Cash 4 Life results and payouts.",
      "download_count": 284770,
      "id": "kwxv-fwze",
      "name": "Lottery Cash 4 Life Winning Numbers: 2014 - 2026 (Retired Game)",
      "tags": [
        "cash 4 life"
      ],
      "updated_at": "2026-09-30T18:26:31.000Z",
      "url": "https://data.ny.gov/d/kwxv-fwze"
    }
  ],
  "limit": 20,
  "offset": 0,
  "source_url": "https://data.ny.gov/api/catalog/v1?domains=data.ny.gov&only=datasets&limit=20&offset=0",
  "total": 1039
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | The unique 4x4 alphanumeric identifier for the dataset on data.ny.gov. |
| `items[].name` | The formal title of the dataset as published in the portal. |
| `items[].api_url` | The direct SODA API endpoint URL to access the dataset's raw records in JSON format. |
| `items[].columns[]` | The column field names available for querying within the dataset. |
| `items[].download_count` | The cumulative number of times the dataset has been accessed or downloaded. |
| `items[].updated_at` | The timestamp indicating when the dataset was last updated, in ISO 8601 format. |
| `items[].category` | The high-level category assigned to the dataset on the portal. |
| `total` | The total number of datasets matching the search criteria across all pages. |

### Notes

- Pagination is controlled using the `limit` (default 20, maximum 100) and `offset` parameters, or via the `continuation` token for cursor-based navigation.
- Dataset identifiers found in `items[].id` can be used to query records directly using [ny-gov/query-dataset](query-dataset.md) or inspect full table schemas via [ny-gov/get-dataset](get-dataset.md).
- Empty or unparameterized requests return a paginated list of all public datasets starting at offset 0.
- Data comes from New York State Open Data (data.ny.gov) and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ny-gov/search-datasets.json`](../../../catalog/models/ny-gov/search-datasets.json) · Store page: https://www.sandbase.ai/model/ny-gov/search-datasets
