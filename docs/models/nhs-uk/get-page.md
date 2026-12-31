# NHS Clinical Guidance Content API: pricing, parameters and code examples

`nhs-uk/get-page` · data API · NHS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nhs-uk%2Fget-page#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

When you have an nhs.uk URL or path and need its structured clinical guidance content.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nhs-uk%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nhs-uk%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nhs-uk/get-page", "url": "https://www.nhs.uk/conditions/abdominal-aortic-aneurysm/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nhs-uk/get-page', {'url': 'https://www.nhs.uk/conditions/abdominal-aortic-aneurysm/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nhs-uk/get-page", {
  "url": "https://www.nhs.uk/conditions/abdominal-aortic-aneurysm/"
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
	result, err := c.Run(ctx, "nhs-uk/get-page", sandbase.Params{
		"url": "https://www.nhs.uk/conditions/abdominal-aortic-aneurysm/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nhs-uk/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full nhs.uk page URL.  |
| `path` | string |  | Relative path on nhs.uk (used if url is omitted).  |

## Details

The NHS Get Page API extracts structured content from nhs.uk condition, medicine, symptom, and clinical guidance pages. It requires either a full nhs.uk URL or a relative site path in the request. The response returns article text, headings, review dates, and related resource links.

### Use cases

- Auditing clinical review timestamps and guidance updates across reference health articles.
- Importing structured condition descriptions and triage advice into a medical knowledge base.
- Mapping related NHS tests and treatments linked from a target condition page.
- Displaying official NHS article summaries and section headings in a patient-facing portal.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nhs-uk/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.nhs.uk/conditions/abdominal-aortic-aneurysm/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | No | Relative path on nhs.uk (used if url is omitted). |
| `url` | string | No | Full nhs.uk page URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "canonical_url": "https://www.nhs.uk/conditions/abdominal-aortic-aneurysm/",
  "date_modified": "2026-11-09T08:38:12+00:00",
  "description": "Find out about abdominal aortic aneurysm, what the symptoms are, how it’s treated, how to lower your risk of getting one and what the causes are.",
  "headings": [
    "Symptoms of abdominal aortic aneurysm"
  ],
  "last_reviewed": "2023-06-14T00:00:00+00:00",
  "related_links": [
    {
      "title": "abdominal aortic aneurysm screening test",
      "url": "https://www.nhs.uk/tests-and-treatments/abdominal-aortic-aneurysm-screening/"
    }
  ],
  "summary": "Find out about abdominal aortic aneurysm, what the symptoms are, how it’s treated, how to lower your risk of getting one and what the causes are.",
  "text": "An abdominal aortic aneurysm (AAA) is a swelling in the aorta, the artery that carries blood from the heart to the tummy (abdomen). Most aneurysms do not cau...",
  "title": "Abdominal aortic aneurysm"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `canonical_url` | The authoritative URL for the NHS page. |
| `date_modified` | The date and time the page was last modified, formatted as an ISO 8601 timestamp. |
| `description` | A short meta description summarizing the page content. |
| `headings[]` | An array of text headers that structure the page content. |
| `last_reviewed` | The date the clinical content was last formally reviewed, formatted as an ISO 8601 timestamp. |
| `related_links[].title` | The label or title of a related NHS guidance or treatment page. |
| `related_links[].url` | The destination URL for the related NHS link. |
| `summary` | An introductory overview of the guidance or medical condition. |
| `text` | The full plain-text content extracted from the main article body. |
| `title` | The primary page title. |

### Notes

- Requests require either `url` or `path`; if both are supplied, `url` takes precedence.
- Date fields such as `date_modified` and `last_reviewed` use ISO 8601 strings with UTC offsets.
- To discover valid paths for conditions and treatments, query [nhs-uk/list-conditions](list-conditions.md) or [nhs-uk/list-medicines](list-medicines.md).
- Data comes from NHS and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nhs-uk/get-page.json`](../../../catalog/models/nhs-uk/get-page.json) · Store page: https://www.sandbase.ai/model/nhs-uk/get-page
