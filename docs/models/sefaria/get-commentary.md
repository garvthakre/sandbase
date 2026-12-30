# Sefaria Get Commentary API: pricing, parameters and code examples

`sefaria/get-commentary` · data API · Sefaria · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sefaria.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sefaria%2Fget-commentary#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for 'what does Rashi say on Genesis 1:1', a Jewish commentary on a Bible verse, or to cite a commentator with author and date.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sefaria%2Fget-commentary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sefaria%2Fget-commentary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sefaria/get-commentary", "commentator": "Rashi", "ref": "Genesis 1:1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sefaria/get-commentary', {'commentator': 'Rashi', 'ref': 'Genesis 1:1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sefaria/get-commentary", {
  "commentator": "Rashi",
  "ref": "Genesis 1:1"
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
	result, err := c.Run(ctx, "sefaria/get-commentary", sandbase.Params{
		"commentator": "Rashi",
		"ref": "Genesis 1:1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sefaria/get-commentary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ref` | string | yes | The base-text ref commented on: Genesis 1:1, Exodus 20:2-3, Psalms 23:1, Berakhot 2a.  |
| `language` | string |  | both: Hebrew (or Aramaic) source and English side by side; hebrew or english: one side only.  |
| `commentator` | string | yes | The commentator as Sefaria titles the series: Rashi, Ramban, Ibn Ezra, Sforno, Rashbam, Or HaChaim, Kli Yakar, Tosafot, Malbim, Radak... get_links with category Commentary lists who comments on a ref.  |
| `max_segments` | number |  | At most this many segments; a whole book or tractate is cut here with truncated true.  |
| `hebrew_version` | string |  | Exact Sefaria versionTitle of the Hebrew edition to use (from versions.hebrew.version_title). It is returned only if its licence permits commercial use.  |
| `english_version` | string |  | Exact Sefaria versionTitle of the English translation to use, e.g. The Holy Scriptures: A New Translation (JPS 1917). It is returned only if its licence permits commercial use.  |

## Details

The Sefaria Get Commentary API retrieves commentary text on a specific Jewish biblical verse or passage from a single classical commentator. It returns segment-by-segment comments with Hebrew and English text side by side, alongside bibliographic metadata such as author details, historical era, and composition period. Requests require the base text reference and the commentator's series name.

### Use cases

- Displaying Rashi's commentary alongside a Torah verse in a study application.
- Fetching Ramban's or Ibn Ezra's perspective on specific biblical verses for comparative text analysis.
- Retrieving bibliographic and historical metadata such as composition dates and locations to cite Jewish commentators.
- Presenting side-by-side Hebrew and English segments for bilingual commentary readers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sefaria/get-commentary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"commentator": "Rashi", "ref": "Genesis 1:1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `commentator` | string | Yes | The commentator as Sefaria titles the series: Rashi, Ramban, Ibn Ezra, Sforno, Rashbam, Or HaChaim, Kli Yakar, Tosafot, Malbim, Radak... get_links with category Commentary lists who comments on a ref. |
| `english_version` | string | No | Exact Sefaria versionTitle of the English translation to use, e.g. The Holy Scriptures: A New Translation (JPS 1917). It is returned only if its licence permits commercial use. |
| `hebrew_version` | string | No | Exact Sefaria versionTitle of the Hebrew edition to use (from versions.hebrew.version_title). It is returned only if its licence permits commercial use. |
| `language` | string | No | both: Hebrew (or Aramaic) source and English side by side; hebrew or english: one side only. |
| `max_segments` | number | No | At most this many segments; a whole book or tractate is cut here with truncated true. |
| `ref` | string | Yes | The base-text ref commented on: Genesis 1:1, Exodus 20:2-3, Psalms 23:1, Berakhot 2a. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Rashi on Genesis 1:1. Hebrew: Pentateuch with Rashi's commentary by M. Rosenbaum and A.M. Silbermann, 1929-1934 (Public Domain); English: Pentateuch with Ras...",
  "book": "Rashi on Genesis",
  "categories": [
    "Tanakh"
  ],
  "collective_title": "Rashi",
  "commentary": {
    "authors": [
      {
        "name": "Rashi",
        "name_he": "רש״י",
        "slug": "rashi"
      }
    ],
    "base_ref": "Genesis 1:1",
    "base_text_titles": [
      "Genesis"
    ],
    "commentator": "Rashi",
    "commentator_he": "רש\"י",
    "composed_approximate": true,
    "composed_from": 1075,
    "composed_place": "Middle-Age France",
    "composed_to": 1105,
    "era": "Rishonim",
    "era_code": "RI",
    "index_title": "Rashi on Genesis",
    "index_url": "https://www.sefaria.org/Rashi_on_Genesis"
  },
  "he_book": "רש\"י על בראשית",
  "he_ref": "רש\"י על בראשית א׳:א׳",
  "next_ref": "Rashi on Genesis 1:2",
  "observed_at_ms": 1798442562884,
  "prev_ref": null,
  "primary_category": "Commentary",
  "ref": "Rashi on Genesis 1:1",
  "section_names": [
    "Chapter"
  ],
  "segment_count": 3,
  "segments": [
    {
      "english": "בראשית IN THE BEGINNING — Rabbi Isaac said: The Torah which is the Law book of Israel should have commenced with the verse (Exodus 12:2) “This month shall be...",
      "hebrew": "בראשית. אָמַר רַבִּי יִצְחָק לֹֹֹֹֹא הָיָה צָרִיךְ לְהַתְחִיל אֶת הַתּוֹרָה אֶלָּא מֵהַחֹדֶשׁ הַזֶּה לָכֶם, שֶׁהִיא מִצְוָה רִאשׁוֹנָה שֶׁנִּצְטַוּוּ בָּהּ י...",
      "ref": "Rashi on Genesis 1:1:1"
    }
  ],
  "truncated": false,
  "url": "https://www.sefaria.org/Rashi_on_Genesis.1.1",
  "versions": {
    "english": {
      "direction": "ltr",
      "language": "en",
      "license": "Public Domain",
      "source": "https://www.nli.org.il/he/books/NNL_ALEPH001969084",
      "version_title": "Pentateuch with Rashi's commentary by M. Rosenbaum and A.M. Silbermann, 1929-1934",
      "version_title_he": "חמישה חומשי תורה עם פירוש רש״י, מ. רוזנבאום וא.מ. סילברמן"
    },
    "hebrew": {
      "direction": "rtl",
      "language": "he",
      "license": "Public Domain",
      "source": "https://www.nli.org.il/he/books/NNL_ALEPH001969084",
      "version_title": "Pentateuch with Rashi's commentary by M. Rosenbaum and A.M. Silbermann, 1929-1934",
      "version_title_he": null
    }
  },
  "withheld": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ref` | The full canonical reference identifier for the commentary section. |
| `book` | The English title of the specific commentary collection. |
| `commentary.authors[].name` | The standardized English name of the commentary's author. |
| `commentary.era` | The historical era classification of the commentator, such as Rishonim or Acharonim. |
| `commentary.composed_from` | The estimated starting year of composition as an integer year. |
| `commentary.composed_place` | The geographic region or location where the commentary was written. |
| `segment_count` | The total number of individual comment segments returned in the response. |
| `segments[].ref` | The specific reference string for an individual comment segment. |
| `segments[].hebrew` | The original Hebrew or Aramaic text of the comment segment. |
| `segments[].english` | The English translation string for the comment segment. |

### Notes

- If a selected commentator does not comment on the specified `ref`, the API returns a `not_found` result; check which commentators exist for a passage using [sefaria/get-links](get-links.md).
- Results are restricted to openly licensed editions (Public Domain, CC0, CC-BY, and CC-BY-SA); texts lacking a compatible license are omitted and flagged in `withheld`.
- Large requests covering extensive passages or entire books can be capped using `max_segments`, which sets `truncated` to `true` when the limit is hit.
- Data comes from Sefaria and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sefaria/get-commentary.json`](../../../catalog/models/sefaria/get-commentary.json) · Store page: https://www.sandbase.ai/model/sefaria/get-commentary
