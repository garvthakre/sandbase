# Banque de France List Statistical Reports API: pricing, parameters and code examples

`banque-france-fr/list-statistical-reports` · data API · Banque de France · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banque-de-france.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=banque-france-fr%2Flist-statistical-reports#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding downloadable Banque de France statistical report archives (such as national financial accounts, balance of payments, and banking tables).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=banque-france-fr%2Flist-statistical-reports#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=banque-france-fr%2Flist-statistical-reports#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "banque-france-fr/list-statistical-reports"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('banque-france-fr/list-statistical-reports', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("banque-france-fr/list-statistical-reports", {});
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
	result, err := c.Run(ctx, "banque-france-fr/list-statistical-reports", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/banque-france-fr/list-statistical-reports` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum reports to return (default 20).  |
| `query` | string |  | Optional full-text search query across report titles and themes (e.g. financial accounts, inflation).  |
| `offset` | number |  | Pagination offset (default 0).  |

## Details

This API lists and searches curated pre-built statistical tables and reports from Banque de France, returning publication dates, thematic classifications, and direct file download URLs. Requests accept pagination controls and an optional text query to filter reports by title or theme.

### Use cases

- Locating downloadable CSV archives for national financial accounts and balance of payments datasets.
- Automating the retrieval of updated Banque de France statistical releases on a recurring schedule.
- Searching pre-built tables for specific macroeconomic topics such as inflation or banking sector statistics.
- Cataloging official French economic data tables and their associated download links.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/banque-france-fr/list-statistical-reports" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum reports to return (default 20). |
| `offset` | number | No | Pagination offset (default 0). |
| `query` | string | No | Optional full-text search query across report titles and themes (e.g. financial accounts, inflation). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "attachment_filename": "CFT_ANNUEL.csv",
      "attachment_format": "csv",
      "attachment_url": "https://webstat.banque-france.fr/api/explore/v2.1/catalog/datasets/tableaux_rapports_preetablis/files/4269058eede26bff187785db1df8c245",
      "external_url": null,
      "published_date": "2026-10-15",
      "report_type": "archive",
      "theme_en": "National Financial Accounts",
      "theme_fr": "Comptes Nationaux Financiers",
      "title_en": "Annual national financial accounts (2020 base)",
      "title_fr": "Comptes nationaux financiers annuels (base 2020)",
      "updated_date": "2026-10-15"
    }
  ],
  "source_url": "https://webstat.banque-france.fr/api/explore/v2.1/catalog/datasets/tableaux_rapports_preetablis/records?limit=20&offset=0",
  "total": 179
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of statistical report records matching the request criteria. |
| `items[].title_en` | The title of the statistical report in English. |
| `items[].theme_en` | The primary subject theme of the report in English, such as National Financial Accounts. |
| `items[].attachment_filename` | The filename of the downloadable report data file. |
| `items[].attachment_format` | The format of the attached data file, such as csv. |
| `items[].attachment_url` | Direct URL to download the report file. |
| `items[].published_date` | The initial publication date of the report in YYYY-MM-DD format. |
| `items[].updated_date` | The latest modification date of the report in YYYY-MM-DD format. |
| `total` | The total count of statistical reports matching the query. |

### Notes

- Pagination is configured using `limit` (default is 20) and `offset` (default is 0).
- Use the `query` parameter to perform full-text searches across both English and French report titles and themes.
- To access individual time series data points rather than pre-built bulk files, use [banque-france-fr/search-series](search-series.md) and [banque-france-fr/get-series](get-series.md).
- Data comes from Banque de France and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/banque-france-fr/list-statistical-reports.json`](../../../catalog/models/banque-france-fr/list-statistical-reports.json) · Store page: https://www.sandbase.ai/model/banque-france-fr/list-statistical-reports
