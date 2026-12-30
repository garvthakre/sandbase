# Bible Hub Get Strongs Entry API: pricing, parameters and code examples

`biblehub/get-strongs-entry` · data API · Bible Hub · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bible-hub.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=biblehub%2Fget-strongs-entry#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up the original word behind a verse, a word study such as agape (G25) or ra'ah (H7462), or the meaning of a Strong's number cited in an interlinear or concordance.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=biblehub%2Fget-strongs-entry#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=biblehub%2Fget-strongs-entry#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "biblehub/get-strongs-entry", "strongs": "G25"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('biblehub/get-strongs-entry', {'strongs': 'G25'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("biblehub/get-strongs-entry", {
  "strongs": "G25"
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
	result, err := c.Run(ctx, "biblehub/get-strongs-entry", sandbase.Params{
		"strongs": "G25",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/biblehub/get-strongs-entry` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `strongs` | string | yes | Strong's number with G (Greek) or H (Hebrew): "G25", "H7462", "g0025", "Greek 25", "H7462a".  |

## Details

This API retrieves a complete public-domain lexicon entry from Bible Hub for a given Strong's number. It returns linguistic metadata including the lemma, transliteration, phonetic spelling, and part of speech, along with entries from historical reference lexicons such as Strong's, Thayer's, or Brown-Driver-Briggs. It requires a Greek or Hebrew Strong's identifier as input.

### Use cases

- Look up the original Greek or Hebrew word and root definition for a Strong's number found in an interlinear Bible.
- Perform lexical word studies on biblical terms such as agape (G25) or ra'ah (H7462).
- Display pronunciation guides, transliterations, and grammatical parts of speech in digital study tools.
- Navigate sequentially through Strong's concordance entries using the adjacent entry identifiers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/biblehub/get-strongs-entry" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"strongs": "G25"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `strongs` | string | Yes | Strong's number with G (Greek) or H (Hebrew): "G25", "H7462", "g0025", "Greek 25", "H7462a". |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "kjv_usage": "(be-)love(-ed)",
  "language": "greek",
  "lemma": "ἀγαπάω",
  "lexicons": [
    {
      "author": "James Strong (1822-1894)",
      "id": "strongs",
      "license": "public_domain",
      "name": "Strong's Exhaustive Concordance",
      "published": "1890",
      "text": "indignation.\n\nPerhaps from agan (much); to love (in a social or moral sense) -- (be-)love(-ed). Compare phileo.\n\nsee GREEK phileo"
    }
  ],
  "next": "G26",
  "observed_at_ms": 1798441703354,
  "omitted": [
    {
      "id": "helps",
      "license": "copyrighted",
      "name": "HELPS Word-studies",
      "reason": "copyrighted work; not served"
    }
  ],
  "part_of_speech": "Verb",
  "phonetic_spelling": "(ag-ap-ah'-o)",
  "previous": "G24",
  "source": {
    "name": "Bible Hub",
    "terms_url": "https://biblehub.com/terms.htm",
    "url": "https://biblehub.com/"
  },
  "strongs": "G25",
  "transliteration": "agapaó",
  "url": "https://biblehub.com/greek/25.htm",
  "word_origin": "[perhaps from agan \"much\" or Hebrew agab]"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `strongs` | The normalized Strong's identifier, consisting of a language prefix (G or H) and reference number. |
| `language` | The language of the biblical term, such as "greek" or "hebrew". |
| `lemma` | The original Greek or Hebrew word in native script. |
| `transliteration` | The romanized spelling of the lemma. |
| `phonetic_spelling` | The phonetic pronunciation guide for the term. |
| `part_of_speech` | The grammatical classification of the term, such as "Verb" or "Noun". |
| `lexicons[].name` | The title of the public-domain reference lexicon, such as "Strong's Exhaustive Concordance" or "Thayer's Greek Lexicon". |
| `lexicons[].text` | The full text definition and lexical commentary from that specific reference work. |
| `omitted[].name` | The name of a copyrighted lexicon present on Bible Hub that was excluded from the response. |
| `next` | The Strong's identifier for the immediate next sequential entry, or null if at the end of the index. |

### Notes

- Accepts various Strong's reference formats including "G25", "H7462", "g0025", "Greek 25", and suffixed entries like "H7462a".
- Copyrighted resources such as HELPS Word-studies and NAS Concordance are omitted and listed in the omitted array.
- Invalid or unassigned numbers return a not_found error.
- To look up the wider verse context where these terms appear, use [biblehub/get-parallel-verse](get-parallel-verse.md).
- Data comes from Bible Hub and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/biblehub/get-strongs-entry.json`](../../../catalog/models/biblehub/get-strongs-entry.json) · Store page: https://www.sandbase.ai/model/biblehub/get-strongs-entry
