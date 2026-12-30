# Bible Hub Get Verse Commentaries API: pricing, parameters and code examples

`biblehub/get-verse-commentaries` · data API · Bible Hub · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bible-hub.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=biblehub%2Fget-verse-commentaries#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Compare how many classic commentators explain one verse in a single call, for a sermon, Bible study, devotional or to check an interpretation.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=biblehub%2Fget-verse-commentaries#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=biblehub%2Fget-verse-commentaries#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "biblehub/get-verse-commentaries", "reference": "John 3:16"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('biblehub/get-verse-commentaries', {'reference': 'John 3:16'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("biblehub/get-verse-commentaries", {
  "reference": "John 3:16"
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
	result, err := c.Run(ctx, "biblehub/get-verse-commentaries", sandbase.Params{
		"reference": "John 3:16",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/biblehub/get-verse-commentaries` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `book` | string |  | Book name, abbreviation or USFM code (John, Jn, JHN, 1 Corinthians, Song of Songs); use with chapter and verse instead of reference.  |
| `verse` | number |  | Verse number, with book and chapter.  |
| `chapter` | number |  | Chapter number, with book.  |
| `reference` | string |  | One verse: book name or abbreviation, chapter and verse, e.g. "John 3:16", "Jn 3:16", "Ps 23:1", "1 Cor 13:4", "Jude 3". Use this or book with chapter and verse.  |
| `commentaries` | array |  | Only these commentaries, by id or name (barnes, "Pulpit Commentary", ellicott, poole, "Matthew Henry").  |

## Details

This API retrieves classic public-domain commentaries for a single Bible verse as displayed on Bible Hub's verse commentary pages. It returns the KJV verse text, navigational links to adjacent verses, and commentary excerpts along with author and licensing details. Requests require either a formatted verse reference string or separate book, chapter, and verse parameters.

### Use cases

- Compare various historical theological interpretations of a single verse side by side.
- Pull classic commentary excerpts into study guides or sermon preparation software.
- Display public-domain commentary texts alongside scripture in reading applications.
- Identify which specific historical commentators have direct notes on a given verse.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/biblehub/get-verse-commentaries" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"reference": "John 3:16"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `book` | string | No | Book name, abbreviation or USFM code (John, Jn, JHN, 1 Corinthians, Song of Songs); use with chapter and verse instead of reference. |
| `chapter` | number | No | Chapter number, with book. |
| `commentaries` | array<string> | No | Only these commentaries, by id or name (barnes, "Pulpit Commentary", ellicott, poole, "Matthew Henry"). |
| `reference` | string | No | One verse: book name or abbreviation, chapter and verse, e.g. "John 3:16", "Jn 3:16", "Ps 23:1", "1 Cor 13:4", "Jude 3". Use this or book with chapter and verse. |
| `verse` | number | No | Verse number, with book and chapter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "book": {
    "id": "JHN",
    "name": "John",
    "slug": "john"
  },
  "chapter": 3,
  "commentaries": [
    {
      "also_in_bible_helloao_org": null,
      "author": "Charles John Ellicott (1819-1905), editor",
      "category": "expository",
      "chapter_url": "https://biblehub.com/commentaries/ellicott/john/3.htm",
      "id": "ellicott",
      "license": "public_domain",
      "name": "Ellicott's Commentary for English Readers",
      "published": "1878-1884",
      "scope": "Old and New Testaments",
      "text": "(16) The last verse has spoken of “every one who believeth.” The thought went beyond the limits that Rabbis set to the kingdom of God. Its only limit is huma...",
      "truncated": false
    }
  ],
  "next": "John 3:17",
  "observed_at_ms": 1798442911161,
  "omitted": [],
  "previous": "John 3:15",
  "reference": "John 3:16",
  "source": {
    "name": "Bible Hub",
    "terms_url": "https://biblehub.com/terms.htm",
    "url": "https://biblehub.com/"
  },
  "url": "https://biblehub.com/commentaries/john/3-16.htm",
  "verse": 16,
  "verse_text": "For God so loved the world, that he gave his only begotten Son, that whosoever believeth in him should not perish, but have everlasting life.",
  "verse_translation": "kjv"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `book.id` | Three-letter USFM identifier for the biblical book, such as JHN. |
| `chapter` | Integer chapter number of the retrieved verse. |
| `verse` | Integer verse number of the retrieved verse. |
| `verse_text` | Full text of the verse in the King James Version (KJV). |
| `commentaries[].id` | Unique string identifier for the commentary work, such as ellicott or benson. |
| `commentaries[].author` | Name and lifespan dates of the commentary's author or editor. |
| `commentaries[].chapter_url` | URL to the full chapter view for this commentary work on Bible Hub. |
| `commentaries[].text` | Excerpted commentary text keyed directly to the requested verse. |
| `commentaries[].truncated` | Boolean indicating whether the commentary text was cut short on the source page. |
| `omitted` | Array of commentary names present on the source page that were excluded because they are not in the public domain. |

### Notes

- You can identify the target verse either by passing a unified string in 'reference' (e.g., 'John 3:16') or by providing 'book', 'chapter', and 'verse' as separate fields.
- Commentaries that span multiple verses are filed under the initial verse; when a note is missing for this reason, it is omitted from 'commentaries' and listed in a 'not_on_page' warning.
- You can filter the returned works by passing commentary identifiers or names to the 'commentaries' array, or inspect available works using [biblehub/list-commentaries](list-commentaries.md).
- Data comes from Bible Hub and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/biblehub/get-verse-commentaries.json`](../../../catalog/models/biblehub/get-verse-commentaries.json) · Store page: https://www.sandbase.ai/model/biblehub/get-verse-commentaries
