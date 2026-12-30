# eCFR (Code of Federal Regulations) Titles API: pricing, parameters and code examples

`ecfr/titles` · data API · eCFR (Code of Federal Regulations) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ecfr-code-of-federal-regulations.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ecfr%2Ftitles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here for provenance: which date the eCFR is current through and when each title last changed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ecfr%2Ftitles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ecfr%2Ftitles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ecfr/titles"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ecfr/titles', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ecfr/titles", {});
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
	result, err := c.Run(ctx, "ecfr/titles", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ecfr/titles` with the body above minus `model`.

## Details

This API returns the complete list of all 50 Code of Federal Regulations (CFR) titles alongside their official names, status flags, and currency dates. It indicates when each title was last amended and when the overall eCFR system was last updated. The endpoint requires no input parameters or request body.

### Use cases

- Check when a specific regulation title was last modified to determine if an internal compliance library needs updating.
- Verify whether the eCFR dataset is currently running an import before executing automated data pipelines.
- Retrieve the complete directory of CFR title numbers and names to populate navigation menus in legal research tools.
- Obtain valid title numbers to query downstream endpoints such as [ecfr/structure](structure.md) or [ecfr/versions](versions.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ecfr/titles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "as_of": "2026-12-22",
  "count": 50,
  "import_in_progress": false,
  "observed_at_ms": 1798436884027,
  "source_url": "https://www.ecfr.gov/api/versioner/v1/titles.json",
  "titles": [
    {
      "latest_amended_on": "2022-12-29",
      "latest_issue_date": "2026-08-10",
      "name": "General Provisions",
      "number": 1,
      "reserved": false,
      "up_to_date_as_of": "2026-12-22",
      "url": "https://www.ecfr.gov/current/title-1"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `as_of` | The date through which the entire eCFR dataset is current, formatted as YYYY-MM-DD. |
| `count` | The total number of titles returned in the titles array. |
| `import_in_progress` | Boolean flag indicating whether a background data import or sync is currently running. |
| `titles[].number` | The numeric identifier of the CFR title, ranging from 1 to 50. |
| `titles[].name` | The official subject or domain name of the CFR title. |
| `titles[].reserved` | Boolean flag indicating whether the title is reserved and contains no active regulations. |
| `titles[].latest_amended_on` | The date of the most recent substantive regulatory amendment applied to this title, formatted as YYYY-MM-DD. |
| `titles[].latest_issue_date` | The issue date of the most recent Federal Register publication affecting this title, formatted as YYYY-MM-DD. |
| `titles[].up_to_date_as_of` | The date through which this specific title has been verified and updated, formatted as YYYY-MM-DD. |

### Notes

- The endpoint takes no query parameters or body and returns all 50 titles in a single, unpaginated response.
- When `import_in_progress` is true, data across titles may be actively updating and temporarily out of sync.
- The integer values in `titles[].number` serve as the primary key required by endpoints like [ecfr/structure](structure.md) and [ecfr/section](section.md).
- Data comes from eCFR (Code of Federal Regulations) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ecfr/titles.json`](../../../catalog/models/ecfr/titles.json) · Store page: https://www.sandbase.ai/model/ecfr/titles
