# Brazil Federal Legislation Act Catalog API: pricing, parameters and code examples

`planalto-gov-br/list-acts` · data API · Brazil Federal Legislation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/brazil-federal-legislation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=planalto-gov-br%2Flist-acts#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Browsing or searching Brazilian federal laws, complementary laws, presidential decrees, or provisional measures by year or keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=planalto-gov-br%2Flist-acts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=planalto-gov-br%2Flist-acts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "planalto-gov-br/list-acts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('planalto-gov-br/list-acts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("planalto-gov-br/list-acts", {});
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
	result, err := c.Run(ctx, "planalto-gov-br/list-acts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/planalto-gov-br/list-acts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Year to list (default 2026 for ordinary_law/decree; optional filter for complementary_law/provisional_measure).  |
| `limit` | number |  | Maximum number of acts to return (default 25).  |
| `query` | string |  | Optional accent-insensitive substring filter on act number, label, summary, or status.  |
| `act_type` | string |  | Legislative act category (default 'ordinary_law').  |

## Details

This API retrieves lists of Brazilian federal legislative acts categorized by type and year, including ordinary laws, complementary laws, decrees, and provisional measures. It accepts optional filter parameters such as act type, year, maximum result count, and a text search query. Each record provides core metadata including act numbers, enactment dates, summaries, and direct links to official statute texts.

### Use cases

- Tracking newly enacted federal ordinary laws and presidential decrees for a specific calendar year.
- Searching federal legislation summaries by keyword to locate relevant legal changes.
- Retrieving act numbers and publication dates to build compliance audit trails.
- Finding official statute URLs to fetch complete legislative texts for legal research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/planalto-gov-br/list-acts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `act_type` | string | No | Legislative act category (default 'ordinary_law'). |
| `limit` | number | No | Maximum number of acts to return (default 25). |
| `query` | string | No | Optional accent-insensitive substring filter on act number, label, summary, or status. |
| `year` | number | No | Year to list (default 2026 for ordinary_law/decree; optional filter for complementary_law/provisional_measure). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "act_type": "ordinary_law",
  "items": [
    {
      "act_label": "Lei nº 15.598, de 23.12.2026",
      "act_number": "15.598",
      "enacted_date": "23.12.2026",
      "published_date": "23.12.2026",
      "status": null,
      "summary": "Altera a Lei nº 14.751, de 12 de dezembro de 2023, para estabelecer, em âmbito nacional, as idades máximas para ingresso nas carreiras das polícias militares...",
      "url": "https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2026/Lei/l15598.htm"
    }
  ],
  "source_url": "https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2026/Lei/_leis2026.htm",
  "total": 277,
  "year": 2026
}
```

### Response fields

| Field | Meaning |
|---|---|
| `act_type` | The category of legislative act returned, such as ordinary_law, complementary_law, decree, or provisional_measure. |
| `items` | Array of legislative act records matching the query parameters. |
| `items[].act_label` | Full descriptive title and identifier of the legislation, including its type, number, and date string. |
| `items[].act_number` | The official act number formatted as a string, typically including thousand separators. |
| `items[].enacted_date` | The enactment date of the act, formatted as DD.MM.YYYY. |
| `items[].published_date` | The official publication date of the act, formatted as DD.MM.YYYY. |
| `items[].status` | Current legal status note for the act, or null if no specific status is noted. |
| `items[].summary` | Official summary (ementa) outlining the purpose and scope of the legislative act. |
| `items[].url` | Direct URL to the official HTML document of the statute on planalto.gov.br. |
| `total` | Total number of acts matching the specified category and filter criteria. |

### Notes

- Dates are provided in 'DD.MM.YYYY' string format rather than ISO-8601.
- The default response returns ordinary laws for 2026 limited to 25 items unless overridden by the 'act_type', 'year', and 'limit' parameters.
- The 'query' parameter performs an accent-insensitive substring match across the act number, label, summary, and status fields.
- To read the complete text of an individual statute located via this endpoint, retrieve it using [planalto-gov-br/get-statute](get-statute.md).
- Data comes from Brazil Federal Legislation and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/planalto-gov-br/list-acts.json`](../../../catalog/models/planalto-gov-br/list-acts.json) · Store page: https://www.sandbase.ai/model/planalto-gov-br/list-acts
