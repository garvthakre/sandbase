# Bambu Lab Printer Specs API: pricing, parameters and code examples

`bambulab/printer-specs` · data API · Bambu Lab · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bambu-lab.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bambulab%2Fprinter-specs#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Checking or comparing printer specifications; call once per printer.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bambulab%2Fprinter-specs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bambulab%2Fprinter-specs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bambulab/printer-specs", "printer": "P1S"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bambulab/printer-specs', {'printer': 'P1S'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bambulab/printer-specs", {
  "printer": "P1S"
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
	result, err := c.Run(ctx, "bambulab/printer-specs", sandbase.Params{
		"printer": "P1S",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bambulab/printer-specs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `printer` | string | yes | One model name as Bambu Lab writes it, e.g. P2S, A1 mini or X1C, ignoring case. An unknown name is refused with the list of models.  |

## Details

Returns detailed hardware and functional specifications for a single Bambu Lab 3D printer model, including physical dimensions, build volume, enclosure status, and supported features. The API requires a single printer model identifier in the request payload.

### Use cases

- Populate technical comparison charts across different Bambu Lab printer models.
- Verify build volume dimensions and enclosure capabilities before starting print jobs.
- Audit supported filament types and temperature limits for specific printer hardware.
- Display hardware specs alongside purchasing options on an e-commerce catalog.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bambulab/printer-specs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"printer": "P1S"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `printer` | string | Yes | One model name as Bambu Lab writes it, e.g. P2S, A1 mini or X1C, ignoring case. An unknown name is refused with the list of models. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "image": "https://portal.bblmw.cn/compare/printer/2nt1ohdkf2f/P1S.png",
  "observed_at_ms": 1798474171903,
  "printer": "P1S",
  "source_url": "https://bambulab.com/en/compare",
  "specs": [
    {
      "name": "Build Volume",
      "note": null,
      "section": "Body",
      "value": "256*256*256 mm³"
    }
  ],
  "summary": "A Reliable Workhorse",
  "updated_at": "2026-08-31T07:39:44.211Z"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `printer` | The normalized model name of the printer matching the requested input. |
| `summary` | Official marketing tagline or summary description for the printer model. |
| `image` | Direct HTTPS URL to an official promotional image of the printer. |
| `source_url` | The Bambu Lab comparison webpage URL where the specification data was captured. |
| `observed_at_ms` | Epoch timestamp in milliseconds representing when the data was retrieved. |
| `updated_at` | ISO 8601 timestamp string indicating when the printer specifications were last updated. |
| `specs[].section` | The category grouping for the specific hardware attribute, such as Body. |
| `specs[].name` | The label of the hardware attribute, such as Build Volume or Enclosed. |
| `specs[].value` | The recorded specification measurement or status, or null if the feature is not supported. |
| `specs[].note` | Supplemental footnote or qualification for the specification, or null if not applicable. |

### Notes

- The `printer` parameter is case-insensitive, accepting values such as `P1S`, `A1 mini`, or `X1C`.
- Invalid or unrecognized printer names return an error response containing the list of valid printer models.
- Unmet features or non-applicable specifications return a `null` value within the `specs` array.
- To retrieve pricing and inventory instead of hardware specifications, use [bambulab/product](product.md).
- Data comes from Bambu Lab and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bambulab/printer-specs.json`](../../../catalog/models/bambulab/printer-specs.json) · Store page: https://www.sandbase.ai/model/bambulab/printer-specs
