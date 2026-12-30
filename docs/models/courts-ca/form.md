# California Courts Form API: pricing, parameters and code examples

`courts-ca/form` · data API · California Courts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/california-courts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=courts-ca%2Fform#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After forms_search or forms_list, or when you already know the form number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=courts-ca%2Fform#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=courts-ca%2Fform#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "courts-ca/form", "form_number": "DISC-001"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('courts-ca/form', {'form_number': 'DISC-001'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("courts-ca/form", {
  "form_number": "DISC-001"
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
	result, err := c.Run(ctx, "courts-ca/form", sandbase.Params{
		"form_number": "DISC-001",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/courts-ca/form` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `form_number` | string | yes | Form number such as `DISC-001` (case-insensitive, `disc001` is accepted) or a pasted https://selfhelp.courts.ca.gov/jcc-form/DISC-001 URL.  |

## Details

This API retrieves detailed metadata for a single California Judicial Council court form using its form number or self-help URL. It returns the form title, a summary description, effective date, direct PDF download link, and related instructional guides. Use this endpoint when you have a specific form identifier from [courts-ca/forms-search](forms-search.md) or [courts-ca/forms-list](forms-list.md).

### Use cases

- Downloading official court form PDFs directly via their static document URLs.
- Checking the latest effective revision date of a specific California court form.
- Retrieving plain-language descriptions and titles to display in legal intake workflows.
- Surfacing official self-help instructional links alongside court forms in legal aid apps.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/courts-ca/form" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"form_number": "DISC-001"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `form_number` | string | Yes | Form number such as `DISC-001` (case-insensitive, `disc001` is accepted) or a pasted https://selfhelp.courts.ca.gov/jcc-form/DISC-001 URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "description": "Tell the other side to answer common questions arising in unlimited (over $35,000 or seeking something other than money) civil cases",
  "effective_date": "2024-01-01",
  "form_number": "DISC-001",
  "observed_at_ms": 1798473692352,
  "pdf_url": "https://www.courts.ca.gov/documents/disc001.pdf",
  "related_links": [
    {
      "title": "How-to instructions for Discovery and Subpoenas",
      "url": "https://www.courts.ca.gov/1093.htm"
    }
  ],
  "title": "Form Interrogatories—General",
  "url": "https://selfhelp.courts.ca.gov/jcc-form/DISC-001"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `form_number` | The normalized identifier of the Judicial Council form, such as DISC-001. |
| `title` | The official title of the court form as a string. |
| `description` | A brief, plain-English summary explaining the purpose and usage of the form. |
| `effective_date` | The date when the current version of the form took effect, formatted as YYYY-MM-DD. |
| `pdf_url` | The direct HTTPS URL to download the official PDF version of the form. |
| `url` | The canonical self-help web page URL for this form. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the form details were captured. |
| `related_links[].title` | The display text for an instructional or self-help link related to the form. |
| `related_links[].url` | The web address pointing to external how-to guides or instructions. |

### Notes

- The `form_number` input is case-insensitive and accepts hyphenated numbers (e.g., `DISC-001`), compact numbers (`disc001`), or full URLs matching `https://selfhelp.courts.ca.gov/jcc-form/*`.
- If the requested form number does not exist or is unrecognized, the API returns a `not_found` error.
- To discover valid form numbers across categories, query [courts-ca/forms-list](forms-list.md) or search by keyword using [courts-ca/forms-search](forms-search.md).
- Data comes from California Courts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/courts-ca/form.json`](../../../catalog/models/courts-ca/form.json) · Store page: https://www.sandbase.ai/model/courts-ca/form
