# STEP Bible Search Lexicon API: pricing, parameters and code examples

`stepbible/search-lexicon` · data API · STEP Bible · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/step-bible.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stepbible%2Fsearch-lexicon#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the Strong's number of a Hebrew or Greek word, or which original words translate an English word, before lookup_lexicon or find_word_occurrences.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stepbible%2Fsearch-lexicon#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stepbible%2Fsearch-lexicon#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stepbible/search-lexicon", "query": "shalom"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stepbible/search-lexicon', {'query': 'shalom'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stepbible/search-lexicon", {
  "query": "shalom"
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
	result, err := c.Run(ctx, "stepbible/search-lexicon", sandbase.Params{
		"query": "shalom",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/stepbible/search-lexicon` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Entries to return; default 20.  |
| `query` | string | yes | English word, transliteration or Hebrew/Greek word.  |
| `language` | string |  | Which lexicon; default both.  |

## Details

This API searches the STEP Bible Hebrew (TBESH) and Greek (TBESG) lexicons by English gloss, transliteration, or original-language text. It requires a query string and supports optional filtering by language and result limit. Responses return matching lexicon entries with Strong's numbers, lemmas, transliterations, and definitions ordered by match quality.

### Use cases

- Find the Strong's number for a Hebrew or Greek word before retrieving detailed lexicon records.
- Identify original-language terms that translate a specific English word.
- Search for Biblical terms using transliterations without requiring original-language keyboards.
- Query original-language lemmas without needing to provide vowel points or accent marks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stepbible/search-lexicon" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "shalom"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Which lexicon; default both. |
| `limit` | number | No | Entries to return; default 20. |
| `query` | string | Yes | English word, transliteration or Hebrew/Greek word. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "STEP Bible (www.STEPBible.org): STEPBible-Data, based on work at Tyndale House Cambridge, CC BY 4.0",
  "count": 8,
  "datasets": [
    {
      "attribution": "STEP Bible (www.STEPBible.org): STEPBible-Data, based on work at Tyndale House Cambridge, CC BY 4.0",
      "commercial_use_allowed": true,
      "id": "TBESH",
      "license": "CC BY 4.0",
      "license_url": "https://creativecommons.org/licenses/by/4.0/",
      "name": "Translators Brief lexicon of Extended Strongs for Hebrew",
      "notes": "Abridged Brown-Driver-Briggs definitions linked to extended Strong's numbers (OpenScriptures), backwardly compatible with original Strong's.",
      "publisher": "STEP Bible (STEPBible.org), based on work at Tyndale House Cambridge",
      "repository_url": "https://github.com/STEPBible/STEPBible-Data",
      "source_url": "https://raw.githubusercontent.com/STEPBible/STEPBible-Data/master/Lexicons/TBESH%20-%20Translators%20Brief%20lexicon%20of%20Extended%20Strongs%20for%20Hebrew..."
    }
  ],
  "entries": [
    {
      "definition": ": peace\n1) completeness, soundness, welfare, peace\n1a) completeness (in number)\n1b) safety, soundness (in body)\n1c) welfare, health, prosperity\n1d) peace, qu...",
      "definition_html": ": peace<br>1) completeness, soundness, welfare, peace<br>1a) completeness (in number)<br>1b) safety, soundness (in body)<br>1c) welfare, health, prosperity<b...",
      "dstrong": "H7965G",
      "estrong": "H7965",
      "gloss": "peace",
      "language": "Hebrew",
      "lemma": "שָׁלוֹם",
      "match": "exact",
      "part_of_speech": "H:N-M",
      "relation": null,
      "transliteration": "sha.lom",
      "ustrong": "H7965G"
    }
  ],
  "observed_at_ms": 1798472942780,
  "query": "shalom",
  "total": 8
}
```

### Response fields

| Field | Meaning |
|---|---|
| `entries[].dstrong` | The disambiguated extended Strong's number assigned to this specific sense or entry. |
| `entries[].estrong` | The base extended Strong's number associated with the lemma. |
| `entries[].lemma` | The lemma in its original Hebrew or Greek script. |
| `entries[].transliteration` | The Latin alphabet transliteration of the original-language lemma. |
| `entries[].gloss` | The short English definition or translation keyword for the entry. |
| `entries[].definition` | The full plain-text definition including numbered semantic senses. |
| `entries[].match` | The relevance ranking category of the match, such as exact, whole-word, or partial. |
| `entries[].part_of_speech` | The grammatical part-of-speech code for the entry. |
| `total` | The total count of matching lexicon entries found for the search query. |

### Notes

- Searches ignore case, accents, and Hebrew vowel pointing in both transliterations and original-language text.
- The `language` parameter accepts 'hebrew' or 'greek'; if omitted, the search runs across both lexicons.
- Entries are sorted by match accuracy: exact matches first, followed by whole-word gloss matches, then partial matches.
- Pass the returned `estrong` or `dstrong` values into [stepbible/lookup-lexicon](lookup-lexicon.md) to load complete lexicon definitions.
- Data comes from STEP Bible and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stepbible/search-lexicon.json`](../../../catalog/models/stepbible/search-lexicon.json) · Store page: https://www.sandbase.ai/model/stepbible/search-lexicon
