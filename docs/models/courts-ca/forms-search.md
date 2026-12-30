# California Courts Forms Search API: pricing, parameters and code examples

`courts-ca/forms-search` · data API · California Courts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/california-courts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=courts-ca%2Fforms-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find a court form when you know a topic (`discovery`, `custody`) or a form number prefix.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=courts-ca%2Fforms-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=courts-ca%2Fforms-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "courts-ca/forms-search", "query": "discovery"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('courts-ca/forms-search', {'query': 'discovery'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("courts-ca/forms-search", {
  "query": "discovery"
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
	result, err := c.Run(ctx, "courts-ca/forms-search", sandbase.Params{
		"query": "discovery",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/courts-ca/forms-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Fulltext search term: topic words or a form number.  |

## Details

Searches the Judicial Council of California form catalog by keyword or form number prefix. It requires a search query string and returns matching form metadata alongside direct PDF download URLs. Results include form titles, numbers, effective dates, and mandatory usage designations.

### Use cases

- Locate downloadable PDF versions of California court forms by topic keywords like custody or discovery.
- Look up a specific court form by its form number prefix to verify its latest revision date.
- Identify whether a specific legal document is mandatory or optional under California court rules.
- Retrieve direct informational page links for court forms to display in legal self-help tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/courts-ca/forms-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "discovery"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Fulltext search term: topic words or a form number. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "forms": [
    {
      "effective_date": "2024-01-01",
      "form_number": "DISC-001",
      "info_url": "https://selfhelp.courts.ca.gov/jcc-form/DISC-001",
      "mandatory": false,
      "pdf_url": "https://www.courts.ca.gov/documents/disc001.pdf",
      "title": "Form Interrogatories—General"
    }
  ],
  "observed_at_ms": 1798473692546,
  "query": "discovery",
  "total": 20,
  "url": "https://selfhelp.courts.ca.gov/find-forms?query=discovery"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `forms` | List of court form records matching the search query. |
| `forms[].effective_date` | Date when the form revision went into effect, formatted as YYYY-MM-DD. |
| `forms[].form_number` | Official Judicial Council form identifier, such as DISC-001. |
| `forms[].info_url` | Web URL to the detailed informational page for the form on the California courts self-help site. |
| `forms[].mandatory` | Boolean indicating whether the form is required for use rather than optional. |
| `forms[].pdf_url` | Direct URL to download the blank PDF document. |
| `forms[].title` | Official title or name of the court form. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the data was retrieved. |
| `query` | The search term submitted in the request. |
| `total` | Total count of matching forms found by the source site. |

### Notes

- Results return on a single page without pagination; queries that yield no matches return an empty forms array and a total of 0.
- The query parameter accepts freeform fulltext search terms or form number identifiers.
- To browse the full form catalog without a search term, use [courts-ca/forms-list](forms-list.md), or inspect a single form using [courts-ca/form](form.md).
- Data comes from California Courts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/courts-ca/forms-search.json`](../../../catalog/models/courts-ca/forms-search.json) · Store page: https://www.sandbase.ai/model/courts-ca/forms-search
