# RFC Editor Get Rfc Errata API: pricing, parameters and code examples

`rfc-editor/get-rfc-errata` · data API · RFC Editor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rfc-editor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rfc-editor%2Fget-rfc-errata#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Check known corrections to an RFC before relying on its text.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rfc-editor%2Fget-rfc-errata#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rfc-editor%2Fget-rfc-errata#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rfc-editor/get-rfc-errata", "rfc_number": "6455"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rfc-editor/get-rfc-errata', {'rfc_number': '6455'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rfc-editor/get-rfc-errata", {
  "rfc_number": "6455"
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
	result, err := c.Run(ctx, "rfc-editor/get-rfc-errata", sandbase.Params{
		"rfc_number": "6455",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rfc-editor/get-rfc-errata` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string |  | Type.  |
| `status` | string |  | Status.  |
| `rfc_number` | string | yes | RFC number as an integer (6455) or a string the site accepts ("6455", "RFC6455", "rfc 6455"). Pattern: ^\s*(?:[Rr][Ff][Cc][ -]?)?0*[0-9]{1,5}\s*$.  |

## Details

This API retrieves all errata records logged against a specific RFC document from the RFC Editor errata database. It requires an RFC number and supports optional filters by erratum status and type. Each record details the original text, corrected text, verification status, and reviewer notes.

### Use cases

- Verify known specification flaws or typos before implementing a network protocol.
- Automate quality checks by filtering for verified technical errata against active RFC standards.
- Supplement standard document displays with real-time corrections and editorial clarifications.
- Audit technical discrepancies between an RFC specification and an existing software implementation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rfc-editor/get-rfc-errata" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"rfc_number": "6455"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `rfc_number` | string | Yes | RFC number as an integer (6455) or a string the site accepts ("6455", "RFC6455", "rfc 6455"). Pattern: ^\s*(?:[Rr][Ff][Cc][ -]?)?0*[0-9]{1,5}\s*$. |
| `status` | string | No | Status. |
| `type` | string | No | Type. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 18,
  "observed_at_ms": 1798472992563,
  "records": [
    {
      "corrected_text": "AQIDBAUGBwgJCgsMDQ4PEA==",
      "date_reported": "2012-03-07",
      "date_verified": "2012-03-22",
      "errata_id": 3150,
      "notes": "The \"test vector\" for Sec-WebSocket-Key encoding, provided in RFC 6455 section 4.1, is wrong.  It was processed by a base 64 encoder that was \"improperly imp...",
      "original_text": "AQIDBAUGBwgJCgsMDQ4PEC==",
      "reported_by": "Robert Munyer",
      "section": "4.1",
      "status": "Verified",
      "type": "Technical",
      "url": "https://errata.rfc-editor.org/eid3150/",
      "verified_by": "Peter Saint-Andre"
    }
  ],
  "rfc_number": 6455,
  "source_url": "https://errata.rfc-editor.org/search/?rfc_number=6455&presentation=records"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of errata records returned in the response. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the data was retrieved. |
| `rfc_number` | The numeric identifier of the RFC queried. |
| `source_url` | The direct URL to the RFC Editor errata search results page. |
| `records[].errata_id` | Unique integer identifier for the erratum entry. |
| `records[].status` | Review state of the erratum, such as Verified, Reported, Held for Document change, or Rejected. |
| `records[].type` | Classification of the erratum, typically Technical or Editorial. |
| `records[].section` | The specific RFC section number affected by the erratum. |
| `records[].original_text` | The original text snippet from the RFC that contains the error. |
| `records[].corrected_text` | The proposed or approved replacement text. |

### Notes

- The rfc_number parameter accepts integers or formatted strings like "6455", "RFC6455", or "rfc 6455".
- Valid RFCs with no filed errata return an empty records array, while invalid or unknown RFC numbers return a not_found error.
- To view the full specification alongside corrections, retrieve the base document using [rfc-editor/get-rfc-text](get-rfc-text.md) or metadata with [rfc-editor/get-rfc](get-rfc.md).
- Data comes from RFC Editor and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rfc-editor/get-rfc-errata.json`](../../../catalog/models/rfc-editor/get-rfc-errata.json) · Store page: https://www.sandbase.ai/model/rfc-editor/get-rfc-errata
