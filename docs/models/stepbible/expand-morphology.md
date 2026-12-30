# STEP Bible Expand Morphology API: pricing, parameters and code examples

`stepbible/expand-morphology` · data API · STEP Bible · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/step-bible.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stepbible%2Fexpand-morphology#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Parse a word: turn the grammar code from get_tagged_verse or a lexicon part of speech into words.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stepbible%2Fexpand-morphology#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stepbible%2Fexpand-morphology#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stepbible/expand-morphology", "code": "V-AAI-3S"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stepbible/expand-morphology', {'code': 'V-AAI-3S'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stepbible/expand-morphology", {
  "code": "V-AAI-3S"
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
	result, err := c.Run(ctx, "stepbible/expand-morphology", sandbase.Params{
		"code": "V-AAI-3S",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/stepbible/expand-morphology` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string | yes | Morphology code: Hebrew/Aramaic (HVqp3ms, HC/Ncmsa, AVqp3ms), Greek (V-AAI-3S, N-NSF, P-1NS + CONJ) or a brief lexicon code (H:N-M, G:V).  |
| `language` | string |  | Which code system; detected from the code when omitted.  |

## Details

This API expands biblical Hebrew, Aramaic, and Greek morphology codes into full grammatical descriptions, plain-English summaries, and contextual examples. It requires a morphology code string and optionally accepts a language parameter to specify the code system.

### Use cases

- Translate raw grammar tags from biblical text endpoints into readable labels for study tools.
- Display detailed grammatical breakdowns such as tense, voice, and mood in lexicon viewer apps.
- Show users translated sample phrases to explain the grammatical function of an ancient word form.
- Validate and map Robinson or TEHMC morphological codes within biblical research databases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stepbible/expand-morphology" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "V-AAI-3S"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | Morphology code: Hebrew/Aramaic (HVqp3ms, HC/Ncmsa, AVqp3ms), Greek (V-AAI-3S, N-NSF, P-1NS + CONJ) or a brief lexicon code (H:N-M, G:V). |
| `language` | string | No | Which code system; detected from the code when omitted. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "STEP Bible (www.STEPBible.org): STEPBible-Data, based on work at Tyndale House Cambridge, CC BY 4.0",
  "code": "V-AAI-3S",
  "datasets": [
    {
      "attribution": "STEP Bible (www.STEPBible.org): STEPBible-Data, based on work at Tyndale House Cambridge, CC BY 4.0",
      "commercial_use_allowed": true,
      "id": "TEGMC",
      "license": "CC BY 4.0",
      "license_url": "https://creativecommons.org/licenses/by/4.0/",
      "name": "Translators Expansion of Greek Morphology Codes",
      "notes": "Robinson Greek morphology codes with Tyndale House extensions, expanded into parsing, meaning and an example.",
      "publisher": "STEP Bible (STEPBible.org), based on work at Tyndale House Cambridge",
      "repository_url": "https://github.com/STEPBible/STEPBible-Data",
      "source_url": "https://raw.githubusercontent.com/STEPBible/STEPBible-Data/master/Morphology%20codes/TEGMC%20-%20Translators%20Expansion%20of%20Greek%20Morphhology%20Codes%2..."
    }
  ],
  "elements": [
    {
      "code": "V-AAI-3S",
      "example": "_he/she/it taught _",
      "explanation": "an ACTION that happened - by a person or thing being discussed",
      "features": {
        "function": "Verb",
        "mood": "Indicative",
        "number": "Singular",
        "person": "3rd",
        "tense": "Aorist",
        "voice": "Active"
      },
      "summary": "Verb Aorist Active Indicative 3rd Singular"
    }
  ],
  "kind": "tagged text",
  "language": "Greek",
  "observed_at_ms": 1798472942373,
  "source_url": "https://raw.githubusercontent.com/STEPBible/STEPBible-Data/master/Morphology%20codes/TEGMC%20-%20Translators%20Expansion%20of%20Greek%20Morphhology%20Codes%2..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `attribution` | The required attribution text and license information for the returned morphology data. |
| `code` | The queried morphology code string, such as a Robinson or TEHMC tag. |
| `datasets[].name` | The full name of the source dataset used to decode the morphological tag. |
| `elements[].code` | The specific morphology code segment corresponding to this breakdown element. |
| `elements[].example` | An English example illustrating how the grammatical form translates in context. |
| `elements[].explanation` | A plain-English description explaining what the grammatical form indicates. |
| `elements[].features` | A key-value object containing individual grammatical properties such as function, tense, voice, mood, person, and number. |
| `elements[].summary` | A concatenated plain-English summary of the parsed grammatical attributes. |
| `language` | The detected or specified language associated with the code, such as Greek, Hebrew, or Aramaic. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds indicating when the data was retrieved or cached. |

### Notes

- Accepted input codes include Hebrew/Aramaic TEHMC codes (such as `HVqp3ms`), Greek Robinson codes (such as `V-AAI-3S`), and shorthand lexicon codes (such as `H:N-M`).
- The `language` parameter is optional and will be automatically inferred from the code format if omitted.
- Use this endpoint to parse raw morphology codes returned by stepbible/get-tagged-verse or [stepbible/lookup-lexicon](lookup-lexicon.md).
- Data comes from STEP Bible and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stepbible/expand-morphology.json`](../../../catalog/models/stepbible/expand-morphology.json) · Store page: https://www.sandbase.ai/model/stepbible/expand-morphology
