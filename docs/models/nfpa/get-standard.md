# NFPA Standard Details API: pricing, parameters and code examples

`nfpa/get-standard` · data API · NFPA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nfpa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nfpa%2Fget-standard#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Checking the current edition, next revision cycle, status, and committee membership openings for a specific NFPA code or standard.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nfpa%2Fget-standard#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nfpa%2Fget-standard#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nfpa/get-standard", "code": "70"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nfpa/get-standard', {'code': '70'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nfpa/get-standard", {
  "code": "70"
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
	result, err := c.Run(ctx, "nfpa/get-standard", sandbase.Params{
		"code": "70",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nfpa/get-standard` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string | yes | NFPA code or standard identifier (e.g. 70, 101, 13, 72, 70E, or NFPA 70).  |

## Details

The NFPA Get Standard API retrieves metadata and development status for a specific NFPA code or standard. It takes a standard identifier, such as a number or code name, and returns details including edition years, document status, committee openings, and official web links.

### Use cases

- Checking which edition year of a specific NFPA standard is currently active.
- Tracking upcoming revision cycles and projected next edition release years.
- Identifying active calls for committee members on specific standard panels.
- Verifying whether a standard is available in the digital NFPA LiNK platform.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nfpa/get-standard" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "70"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | NFPA code or standard identifier (e.g. 70, 101, 13, 72, 70E, or NFPA 70). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "available_in_link": true,
  "call_for_members": "NEC Code-Making Panel 2 (NEC-P02): The NEC Code Making Panel 2 is responsible for requirements of the National Electrical Code® (NFPA 70®) in Article 210, Ar...",
  "code": "70",
  "current_edition_year": "2026",
  "description": "During its revision cycle, the National Electrical Code (NEC) is updated to reflect advancements in electrical design, installation, and safety practices.",
  "document_id": "229",
  "modified_date": "2026-12-17T21:19:23.36",
  "name": "National Electrical Code®",
  "next_edition_year": "2029",
  "stage": null,
  "status": "Active",
  "url": "https://www.nfpa.org/codes-and-standards/nfpa-70-standard-development/70"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | The standard or code identifier, such as '70'. |
| `name` | The official full title of the NFPA code or standard. |
| `document_id` | The internal document identifier assigned by NFPA as a string. |
| `status` | The current lifecycle status of the standard, such as 'Active'. |
| `current_edition_year` | The four-digit release year of the currently active edition. |
| `next_edition_year` | The four-digit target year for the subsequent standard revision. |
| `available_in_link` | A boolean indicating whether the standard is accessible via the NFPA LiNK platform. |
| `call_for_members` | Text describing open panel or committee positions and application details, or null if none. |
| `modified_date` | The ISO 8601 timestamp when the standard entry was last updated. |
| `url` | The direct web URL to the standard's development page on the NFPA website. |

### Notes

- The `code` parameter accepts identifiers with or without the 'NFPA' prefix (for example, '70' or 'NFPA 70').
- Fields such as `stage` or `call_for_members` can return null if no active development stage or committee recruitment is underway.
- To access broader page content or panel resources, refer to [nfpa/get-page](get-page.md) and [nfpa/list-committee-resources](list-committee-resources.md).
- Data comes from NFPA and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nfpa/get-standard.json`](../../../catalog/models/nfpa/get-standard.json) · Store page: https://www.sandbase.ai/model/nfpa/get-standard
