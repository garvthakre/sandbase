# STEP Bible Lookup Lexicon API: pricing, parameters and code examples

`stepbible/lookup-lexicon` · data API · STEP Bible · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/step-bible.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stepbible%2Flookup-lexicon#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up biblical Hebrew and Greek lexicon data by Strong's number. Get definitions, original lemmas, transliterations, and parts of speech.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stepbible%2Flookup-lexicon#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stepbible%2Flookup-lexicon#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stepbible/lookup-lexicon", "strongs": "G0026"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stepbible/lookup-lexicon', {'strongs': 'G0026'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stepbible/lookup-lexicon", {
  "strongs": "G0026"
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
	result, err := c.Run(ctx, "stepbible/lookup-lexicon", sandbase.Params{
		"strongs": "G0026",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/stepbible/lookup-lexicon` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `strongs` | string | yes | Strong's number: H for Hebrew, G for Greek, leading zeros optional, optionally with STEP's disambiguation letter (G26, G0026, H430, H0430G, H7225G). Pattern: ^\s*[HhGg]\d{1,5}[A-Za-z]{0,2}\s*$.  |

## Details

The STEP Bible Lookup Lexicon API retrieves dictionary definitions and lexical data for biblical Hebrew and Greek terms using Strong's numbers. It returns every distinguished meaning under the number from the TBESH (Hebrew) or TBESG (Greek) lexicons, including original lemma, transliteration, part of speech, gloss, and full plain text or HTML definitions. Requests require a single Strong's identifier.

### Use cases

- Displaying word definitions and parts of speech in interlinear Bible study tools.
- Resolving disambiguated meanings for Strong's numbers extracted using stepbible/get-tagged-verse.
- Rendering formatted lexicon entries with HTML markup in reading applications.
- Fetching transliterations and short English glosses for biblical vocabulary study cards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stepbible/lookup-lexicon" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"strongs": "G0026"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `strongs` | string | Yes | Strong's number: H for Hebrew, G for Greek, leading zeros optional, optionally with STEP's disambiguation letter (G26, G0026, H430, H0430G, H7225G). Pattern: ^\s*[HhGg]\d{1,5}[A-Za-z]{0,2}\s*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "STEP Bible (www.STEPBible.org): STEPBible-Data, based on work at Tyndale House Cambridge, CC BY 4.0",
  "count": 1,
  "datasets": [
    {
      "attribution": "STEP Bible (www.STEPBible.org): STEPBible-Data, based on work at Tyndale House Cambridge, CC BY 4.0",
      "commercial_use_allowed": true,
      "id": "TBESG",
      "license": "CC BY 4.0",
      "license_url": "https://creativecommons.org/licenses/by/4.0/",
      "name": "Translators Brief lexicon of Extended Strongs for Greek",
      "notes": "Brief definitions of every Greek Bible word (NT, LXX, Apocrypha and variants), from a corrected Abbott-Smith where available; backwardly compatible with orig...",
      "publisher": "STEP Bible (STEPBible.org), based on work at Tyndale House Cambridge",
      "repository_url": "https://github.com/STEPBible/STEPBible-Data",
      "source_url": "https://raw.githubusercontent.com/STEPBible/STEPBible-Data/master/Lexicons/TBESG%20-%20Translators%20Brief%20lexicon%20of%20Extended%20Strongs%20for%20Greek%..."
    }
  ],
  "entries": [
    {
      "definition": "ἀγάπη, -ης, ἡ\n[in LXX for אַהֲבָה, which is also rendered by ἀγάπησις and φιλία ;]\nlove, goodwill, esteem. Outside of bibl. and eccl. books, there is no clea...",
      "definition_html": "<b>ἀγάπη</b>, -ης, ἡ <BR /> [in LXX for אַהֲבָה, which is also rendered by ἀγάπησις and φιλία ;] <BR /> <b>love, goodwill, esteem</b>. Outside of bibl. and e...",
      "dstrong": "G0026",
      "estrong": "G0026",
      "gloss": "love",
      "lemma": "ἀγάπη",
      "part_of_speech": "G:N-F",
      "relation": null,
      "transliteration": "agapē",
      "ustrong": "G0026"
    }
  ],
  "language": "Greek",
  "observed_at_ms": 1798472942433,
  "source_url": "https://raw.githubusercontent.com/STEPBible/STEPBible-Data/master/Lexicons/TBESG%20-%20Translators%20Brief%20lexicon%20of%20Extended%20Strongs%20for%20Greek%...",
  "strongs": "G0026"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of lexical entries returned for the requested Strong's identifier. |
| `datasets[].id` | The identifier of the source lexicon, such as TBESG for Greek or TBESH for Hebrew. |
| `entries[].dstrong` | The disambiguated Strong's identifier assigned by STEP Bible to separate distinct lexical meanings. |
| `entries[].lemma` | The dictionary form of the biblical word written in original Greek or Hebrew script. |
| `entries[].transliteration` | The Latin alphabet transliteration of the original lemma. |
| `entries[].part_of_speech` | The grammatical category and morphology code for the entry (for example, 'G:N-F' for Greek feminine noun). |
| `entries[].gloss` | A short, one- or two-word English translation summary. |
| `entries[].definition` | The complete lexical entry and usage notes formatted as plain text. |
| `entries[].definition_html` | The complete lexical entry formatted with HTML tags such as <b> and <BR />. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the response was generated. |

### Notes

- The `strongs` parameter accepts Hebrew ('H') or Greek ('G') identifiers with optional leading zeros and STEP disambiguation letters (e.g., 'G26', 'G0026', 'H430', or 'H0430G').
- If you only have an English word or original script lemma instead of a Strong's number, use [stepbible/search-lexicon](search-lexicon.md) first to locate the identifier.
- Returned lexical definitions and datasets carry attribution requirements under the CC BY 4.0 license.
- Data comes from STEP Bible and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stepbible/lookup-lexicon.json`](../../../catalog/models/stepbible/lookup-lexicon.json) · Store page: https://www.sandbase.ai/model/stepbible/lookup-lexicon
