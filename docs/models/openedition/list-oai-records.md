# OpenEdition List Oai Records API: pricing, parameters and code examples

`openedition/list-oai-records` · data API · OpenEdition · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openedition.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openedition%2Flist-oai-records#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To retrieve structured bibliographic records for a specific OpenEdition journal or book collection via OAI-PMH.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openedition%2Flist-oai-records#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openedition%2Flist-oai-records#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openedition/list-oai-records", "set": "journals:cybergeo"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openedition/list-oai-records', {'set': 'journals:cybergeo'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openedition/list-oai-records", {
  "set": "journals:cybergeo"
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
	result, err := c.Run(ctx, "openedition/list-oai-records", sandbase.Params{
		"set": "journals:cybergeo",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openedition/list-oai-records` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `set` | string | yes | OAI-PMH setSpec (e.g. 'journals:cybergeo').  |
| `from` | string |  | Optional ISO-8601 start date filter (YYYY-MM-DD).  |
| `limit` | number |  | Limit.  |
| `until` | string |  | Optional ISO-8601 end date filter (YYYY-MM-DD).  |

## Details

This API retrieves Dublin Core bibliographic records from OpenEdition's OAI-PMH repository for a specified publication set. It requires an OAI-PMH setSpec identifier and supports optional date filters and record limits.

### Use cases

- Harvest new article metadata from a specific OpenEdition journal into an institutional repository.
- Track publications updated within a specific time window for automated indexing.
- Extract bibliographic records including DOIs, authors, and abstracts for citation analysis.
- Sync collection records from book series or journals into digital library catalogs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openedition/list-oai-records" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"set": "journals:cybergeo"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `from` | string | No | Optional ISO-8601 start date filter (YYYY-MM-DD). |
| `limit` | number | No | Limit. |
| `set` | string | Yes | OAI-PMH setSpec (e.g. 'journals:cybergeo'). |
| `until` | string | No | Optional ISO-8601 end date filter (YYYY-MM-DD). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "creators": [
        "Cottineau-Mugadza, Clémentine"
      ],
      "date": "2026-12-17T01:00:00Z",
      "datestamp": "2026-12-17T10:17:06Z",
      "description": "Scientific publication has increased drastically in past decades, in urbanism as much as in other fields, and keeping up to date with findings from the liter...",
      "identifier": "oai:revues.org:cybergeo/43870",
      "language": "en",
      "title": "Open-source R framework for systematic literature reviews in urbanism",
      "url": "https://doi.org/10.4000/17c2z"
    }
  ],
  "resumption_token": "metadataPrefix%3Doai_dc%26set%3Djournals%253Acybergeo%26until%3D2026-12-28T15%253A49%253A20Z%26cursor%3D10",
  "set": "journals:cybergeo"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of bibliographic records returned in the current response. |
| `items[].identifier` | The unique OAI-PMH identifier string for the publication record. |
| `items[].title` | The full title of the article or publication. |
| `items[].creators[]` | The name of an author or contributor associated with the publication. |
| `items[].date` | The publication timestamp formatted as an ISO-8601 UTC string. |
| `items[].datestamp` | The ISO-8601 UTC timestamp indicating when the OAI-PMH record was last modified. |
| `items[].description` | An abstract or summary of the publication's content. |
| `items[].language` | The ISO language code representing the primary language of the text. |
| `items[].url` | The persistent DOI link pointing directly to the published work. |
| `resumption_token` | A token string used to retrieve the next page of records in the harvest sequence. |

### Notes

- Date filters for 'from' and 'until' must be formatted as ISO-8601 calendar dates (YYYY-MM-DD).
- Use the 'resumption_token' to paginate through large sets when total records exceed the requested 'limit'.
- To find valid setSpec identifiers for journals, use [openedition/list-journals](list-journals.md), or search content via [openedition/search-publications](search-publications.md).
- Data comes from OpenEdition and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openedition/list-oai-records.json`](../../../catalog/models/openedition/list-oai-records.json) · Store page: https://www.sandbase.ai/model/openedition/list-oai-records
