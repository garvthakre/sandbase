# Free Use Bible API Get Cross References API: pricing, parameters and code examples

`bible-helloao/get-cross-references` · data API · Free Use Bible API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/free-use-bible-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bible-helloao%2Fget-cross-references#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find related verses or parallel passages for a verse, build a topical Bible study, or support a claim with other scripture.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bible-helloao%2Fget-cross-references#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bible-helloao%2Fget-cross-references#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bible-helloao/get-cross-references", "reference": "John 3:16"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bible-helloao/get-cross-references', {'reference': 'John 3:16'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bible-helloao/get-cross-references", {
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
	result, err := c.Run(ctx, "bible-helloao/get-cross-references", sandbase.Params{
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

Same call via the path form: `POST /v1/api/bible-helloao/get-cross-references` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `book` | string |  | Book name, abbreviation or USFM code (John, Jn, JHN, 1 Corinthians, Song of Songs); use with chapter instead of reference.  |
| `limit` | number |  | Cross references per verse, highest score first; default 10.  |
| `chapter` | number |  | Chapter number, with book.  |
| `min_score` | number |  | Keep only references with at least this many net votes.  |
| `reference` | string |  | A Bible reference: book name or abbreviation, chapter and optional verse or range, e.g. "John 3:16", "Jn 3:16-18", "1 Cor 13", "Ps 23", "Rom 8:28-9:1", "Gen. 1:1". Single-chapter books take verses directly ("Jude 3").…  |
| `verse_end` | number |  | Last verse, with verse_start; defaults to verse_start.  |
| `verse_start` | number |  | First verse, with book and chapter; omit for the whole chapter.  |

## Details

This API retrieves community-ranked cross references and related scripture passages for a specific Bible verse, verse range, or chapter. Requests require either a single reference string (such as "John 3:16") or a book identifier paired with a chapter number. The returned payload contains metadata about the dataset and an array of cross references sorted by user vote score.

### Use cases

- Display parallel verses and thematic cross references alongside a primary scripture reading view.
- Filter for high-confidence related verses using minimum score thresholds during topical Bible study prep.
- Generate scripture-backed citation suggestions for study bibles or reference tools.
- Fetch associated verses across books to construct visual topical connection graphs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bible-helloao/get-cross-references" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"reference": "John 3:16"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `book` | string | No | Book name, abbreviation or USFM code (John, Jn, JHN, 1 Corinthians, Song of Songs); use with chapter instead of reference. |
| `chapter` | number | No | Chapter number, with book. |
| `limit` | number | No | Cross references per verse, highest score first; default 10. |
| `min_score` | number | No | Keep only references with at least this many net votes. |
| `reference` | string | No | A Bible reference: book name or abbreviation, chapter and optional verse or range, e.g. "John 3:16", "Jn 3:16-18", "1 Cor 13", "Ps 23", "Rom 8:28-9:1", "Gen. 1:1". Single-chapter books take verses directly ("Jude 3"). Use this or book with chapter. |
| `verse_end` | number | No | Last verse, with verse_start; defaults to verse_start. |
| `verse_start` | number | No | First verse, with book and chapter; omit for the whole chapter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "dataset": {
    "attribution": "Cross references from OpenBible.info (CC BY 4.0), via the Free Use Bible API",
    "id": "open-cross-ref",
    "license_notes": "Changes were made to the data to fit the Free Use Bible API format.",
    "license_url": "https://creativecommons.org/licenses/by/4.0/",
    "name": "Bible Cross References",
    "website": "https://www.openbible.info/labs/cross-references/"
  },
  "observed_at_ms": 1798442333136,
  "reference": "John 3:16",
  "source_url": "https://bible.helloao.org/api/d/open-cross-ref/JHN/3.json",
  "verses": [
    {
      "reference": "John 3:16",
      "references": [
        {
          "book": "ROM",
          "book_name": "Romans",
          "chapter": 5,
          "end_verse": null,
          "reference": "Romans 5:8",
          "score": 935,
          "verse": 8
        }
      ],
      "verse": 16
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of cross reference entries returned in the response. |
| `reference` | The input Bible passage or verse reference parsed by the service. |
| `observed_at_ms` | The timestamp in milliseconds indicating when the data was observed or generated. |
| `verses[]` | The list of source verses queried, each containing its associated cross references. |
| `verses[].reference` | The specific source verse string being referenced (for example, "John 3:16"). |
| `verses[].verse` | The integer verse number within the source chapter. |
| `verses[].references[]` | The array of external passages related to the source verse, ordered by vote score. |
| `verses[].references[].book` | The three-letter USFM code representing the referenced book (such as "ROM" or "1JN"). |
| `verses[].references[].reference` | The human-readable string representation of the referenced passage. |
| `verses[].references[].score` | The integer vote score indicating the community ranking strength of the cross reference. |

### Notes

- Specify either a combined string like "reference": "John 3:16" or separate "book" and "chapter" values, optionally bounded by "verse_start" and "verse_end".
- Queries are limited to one chapter per API request.
- Results default to 10 cross references per verse, but can be adjusted using "limit" and filtered by net votes with "min_score".
- The API returns reference citations and scores only; to retrieve the actual scripture text for each reference, use the [bible-helloao/get-passage](get-passage.md) endpoint.
- Data comes from Free Use Bible API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bible-helloao/get-cross-references.json`](../../../catalog/models/bible-helloao/get-cross-references.json) · Store page: https://www.sandbase.ai/model/bible-helloao/get-cross-references
