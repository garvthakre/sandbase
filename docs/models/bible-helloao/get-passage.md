# Free Use Bible API Get Passage API: pricing, parameters and code examples

`bible-helloao/get-passage` · data API · Free Use Bible API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/free-use-bible-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bible-helloao%2Fget-passage#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Quote, look up or check a Bible verse or scripture passage, read a chapter for daily Bible reading or a devotional, or compare translations such as KJV and BSB (one call per translation).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bible-helloao%2Fget-passage#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bible-helloao%2Fget-passage#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bible-helloao/get-passage", "reference": "John 3:16-18"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bible-helloao/get-passage', {'reference': 'John 3:16-18'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bible-helloao/get-passage", {
  "reference": "John 3:16-18"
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
	result, err := c.Run(ctx, "bible-helloao/get-passage", sandbase.Params{
		"reference": "John 3:16-18",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bible-helloao/get-passage` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `book` | string |  | Book name, abbreviation or USFM code (John, Jn, JHN, 1 Corinthians, Song of Songs); use with chapter instead of reference.  |
| `chapter` | number |  | Chapter number, with book.  |
| `reference` | string |  | A Bible reference: book name or abbreviation, chapter and optional verse or range, e.g. "John 3:16", "Jn 3:16-18", "1 Cor 13", "Ps 23", "Rom 8:28-9:1", "Gen. 1:1". Single-chapter books take verses directly ("Jude 3").…  |
| `verse_end` | number |  | Last verse, with verse_start; defaults to verse_start.  |
| `translation` | string |  | Translation id or abbreviation: BSB (default), KJV, WEB, ASV, YLT, Darby, DRA, or an id from list_translations such as spa_bes. Ids are also matched case-insensitively and by short name.  |
| `verse_start` | number |  | First verse, with book and chapter; omit for the whole chapter.  |
| `include_footnotes` | boolean |  | Also return the translation footnotes for the returned verses.  |

## Details

This API retrieves scripture passages and individual verses for specified Bible references or structured book, chapter, and verse ranges. It returns the combined passage text, verse-by-verse breakdowns, translator footnotes, book details, and translation licensing terms. Requests require either a single reference string or a book name combined with a chapter number.

### Use cases

- Displaying a daily devotional reading or Bible chapter on a web page or mobile app.
- Looking up specific verse citations to quote within articles or study materials.
- Comparing verse wording across different public-domain and open translations like the KJV and BSB.
- Fetching structured verse text along with translator footnotes for study tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bible-helloao/get-passage" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"reference": "John 3:16-18"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `book` | string | No | Book name, abbreviation or USFM code (John, Jn, JHN, 1 Corinthians, Song of Songs); use with chapter instead of reference. |
| `chapter` | number | No | Chapter number, with book. |
| `include_footnotes` | boolean | No | Also return the translation footnotes for the returned verses. |
| `reference` | string | No | A Bible reference: book name or abbreviation, chapter and optional verse or range, e.g. "John 3:16", "Jn 3:16-18", "1 Cor 13", "Ps 23", "Rom 8:28-9:1", "Gen. 1:1". Single-chapter books take verses directly ("Jude 3"). Use this or book with chapter. |
| `translation` | string | No | Translation id or abbreviation: BSB (default), KJV, WEB, ASV, YLT, Darby, DRA, or an id from list_translations such as spa_bes. Ids are also matched case-insensitively and by short name. |
| `verse_end` | number | No | Last verse, with verse_start; defaults to verse_start. |
| `verse_start` | number | No | First verse, with book and chapter; omit for the whole chapter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "book": {
    "common_name": "John",
    "english_name": "John",
    "id": "JHN",
    "name": "John",
    "number_of_chapters": 21
  },
  "footnotes": [],
  "observed_at_ms": 1798442336298,
  "reference": "John 3:16-18",
  "source_urls": [
    "https://bible.helloao.org/api/BSB/JHN/3.json"
  ],
  "text": "For God so loved the world that He gave His one and only Son, that everyone who believes in Him shall not perish but have eternal life. For God did not send ...",
  "translation": {
    "english_name": "Berean Standard Bible",
    "id": "BSB",
    "language": "eng",
    "language_english_name": "English",
    "language_name": "English",
    "license": {
      "attribution_required": false,
      "commercial_use_allowed": true,
      "copyleft": false,
      "derivatives_allowed": true,
      "notice": null,
      "public_domain": true,
      "url": "https://berean.bible/"
    },
    "name": "Berean Standard Bible",
    "number_of_books": 66,
    "short_name": "BSB",
    "text_direction": "ltr",
    "total_chapters": 1189,
    "total_verses": 31086,
    "website": "https://berean.bible/"
  },
  "verses": [
    {
      "chapter": 3,
      "reference": "John 3:16",
      "text": "For God so loved the world that He gave His one and only Son, that everyone who believes in Him shall not perish but have eternal life.",
      "verse": 16
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `book.name` | The standard display name of the Bible book. |
| `book.id` | The three-letter USFM identifier code for the book, such as JHN. |
| `reference` | The normalized reference string for the requested passage range. |
| `text` | The complete passage text joined into a single string. |
| `translation.id` | The unique identifier or abbreviation for the selected translation, such as BSB or KJV. |
| `translation.license.commercial_use_allowed` | A boolean indicating whether the translation license permits commercial use. |
| `verses[].reference` | The scripture citation for an individual verse, including book, chapter, and verse number. |
| `verses[].text` | The full text content of a single verse. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the passage was retrieved. |

### Notes

- You can specify passages using either a single string in `reference` (e.g., "Rom 8:28-9:1") or by combining `book` and `chapter` with optional `verse_start` and `verse_end` integers.
- A single call supports up to 5 consecutive chapters; requesting an end verse beyond the chapter length will automatically clamp to the last available verse.
- Translations default to the Berean Standard Bible (BSB); use [bible-helloao/list-translations](list-translations.md) to discover other supported translation IDs like KJV, WEB, and ASV.
- Modern proprietary translations including NIV, ESV, NASB, and NLT are not supported.
- Data comes from Free Use Bible API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bible-helloao/get-passage.json`](../../../catalog/models/bible-helloao/get-passage.json) · Store page: https://www.sandbase.ai/model/bible-helloao/get-passage
