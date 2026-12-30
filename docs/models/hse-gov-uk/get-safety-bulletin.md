# UK Health and Safety Executive Get Safety Bulletin API: pricing, parameters and code examples

`hse-gov-uk/get-safety-bulletin` · data API · UK Health and Safety Executive · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/uk-health-and-safety-executive.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hse-gov-uk%2Fget-safety-bulletin#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving the full hazard description, required actions, and legal guidance of a specific HSE safety notice.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hse-gov-uk%2Fget-safety-bulletin#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hse-gov-uk%2Fget-safety-bulletin#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hse-gov-uk/get-safety-bulletin", "url": "https://www.hse.gov.uk/safetybulletins/offshore-elevated-cabin-floor-windows.htm"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hse-gov-uk/get-safety-bulletin', {'url': 'https://www.hse.gov.uk/safetybulletins/offshore-elevated-cabin-floor-windows.htm'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hse-gov-uk/get-safety-bulletin", {
  "url": "https://www.hse.gov.uk/safetybulletins/offshore-elevated-cabin-floor-windows.htm"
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
	result, err := c.Run(ctx, "hse-gov-uk/get-safety-bulletin", sandbase.Params{
		"url": "https://www.hse.gov.uk/safetybulletins/offshore-elevated-cabin-floor-windows.htm",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hse-gov-uk/get-safety-bulletin` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full www.hse.gov.uk/safetybulletins/ URL.  |
| `path` | string |  | Bulletin filename under /safetybulletins/ (e.g. offshore-elevated-cabin-floor-windows.htm).  |

## Details

This API retrieves the full content of a UK Health and Safety Executive (HSE) safety bulletin, including the issue summary, hazard details, and guidance. It requires either the bulletin filename path or the full HSE safety bulletin URL as an input parameter.

### Use cases

- Fetching actionable safety instructions and hazard overviews for workplace risk assessments.
- Extracting departmental bulletin numbers and target audiences for compliance records.
- Monitoring legal guidance and required actions for specific industrial machinery or offshore risks.
- Ingesting full HSE safety notice texts into internal incident and safety management software.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hse-gov-uk/get-safety-bulletin" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.hse.gov.uk/safetybulletins/offshore-elevated-cabin-floor-windows.htm"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | No | Bulletin filename under /safetybulletins/ (e.g. offshore-elevated-cabin-floor-windows.htm). |
| `url` | string | No | Full www.hse.gov.uk/safetybulletins/ URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_text": "Department name: Energy Division (ED)\nBulletin number: ED03-2026 Issue date: 09/26 Target audience: Offshore installation duty holders, suppliers and manufac...",
  "headings": [
    "Health and Safety Executive - Safety notice"
  ],
  "title": "Offshore - Elevated cabin floor windows",
  "url": "https://www.hse.gov.uk/safetybulletins/offshore-elevated-cabin-floor-windows.htm"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The primary headline or topic of the safety bulletin. |
| `url` | The full canonical URL of the HSE safety bulletin page. |
| `body_text` | The full plain-text body of the bulletin, containing details like department name, bulletin number, issue date, target audience, and corrective guidance. |
| `headings` | A list of all section headers extracted from the bulletin document. |
| `headings[]` | An individual section heading string, indicating topics like problem outlines, actions, or regulatory issues. |

### Notes

- You can locate valid bulletin paths and URLs by querying [hse-gov-uk/list-safety-bulletins](list-safety-bulletins.md).
- Requests can supply either a filename via the `path` parameter (such as `offshore-elevated-cabin-floor-windows.htm`) or a complete web address via `url`.
- Metadata such as issue dates, bulletin numbers, and target audiences are formatted as plain text inside the `body_text` field separated by newlines.
- Data comes from UK Health and Safety Executive and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hse-gov-uk/get-safety-bulletin.json`](../../../catalog/models/hse-gov-uk/get-safety-bulletin.json) · Store page: https://www.sandbase.ai/model/hse-gov-uk/get-safety-bulletin
