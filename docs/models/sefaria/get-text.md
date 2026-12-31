# Sefaria Source Text API: pricing, parameters and code examples

`sefaria/get-text` · data API · Sefaria · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sefaria.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sefaria%2Fget-text#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for a Bible verse or chapter in Hebrew or English, a Torah portion, a Talmud daf or any Jewish source by its citation, and to check a quotation against the text.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sefaria%2Fget-text#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sefaria%2Fget-text#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sefaria/get-text", "ref": "Rashi on Genesis 1:1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sefaria/get-text', {'ref': 'Rashi on Genesis 1:1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sefaria/get-text", {
  "ref": "Rashi on Genesis 1:1"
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
	result, err := c.Run(ctx, "sefaria/get-text", sandbase.Params{
		"ref": "Rashi on Genesis 1:1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sefaria/get-text` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ref` | string | yes | A Sefaria ref, in Sefaria's own syntax: Genesis 1:1, Gen. 1:1-3, Exodus 20, Psalms 23, Berakhot 2a, Mishnah Berakhot 1:1, Rashi on Genesis 1:1, Mishneh Torah, Foundations of the Torah 1:1.  |
| `language` | string |  | both: Hebrew (or Aramaic) source and English side by side; hebrew or english: one side only.  |
| `max_segments` | number |  | At most this many segments; a whole book or tractate is cut here with truncated true.  |
| `hebrew_version` | string |  | Exact Sefaria versionTitle of the Hebrew edition to use (from versions.hebrew.version_title). It is returned only if its licence permits commercial use.  |
| `english_version` | string |  | Exact Sefaria versionTitle of the English translation to use, e.g. The Holy Scriptures: A New Translation (JPS 1917). It is returned only if its licence permits commercial use.  |

## Details

Returns segments of text from the Hebrew Bible, Talmud, Midrash, and related Jewish texts along with their references, Hebrew source, and English translation. Requests require a textual reference string and can optionally specify version titles, language display options, and segment limits. HTML tags and footnotes are stripped, and only commercially usable versions such as Public Domain or Creative Commons are returned.

### Use cases

- Retrieve a specific Torah verse or chapter with Hebrew and English text side by side.
- Display a designated page (daf) of the Talmud or section of Mishnah within a study app.
- Look up classical commentaries on a biblical passage, such as Rashi on Genesis.
- Verify citations and exact wording against public domain Hebrew and English editions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sefaria/get-text" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ref": "Rashi on Genesis 1:1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `english_version` | string | No | Exact Sefaria versionTitle of the English translation to use, e.g. The Holy Scriptures: A New Translation (JPS 1917). It is returned only if its licence permits commercial use. |
| `hebrew_version` | string | No | Exact Sefaria versionTitle of the Hebrew edition to use (from versions.hebrew.version_title). It is returned only if its licence permits commercial use. |
| `language` | string | No | both: Hebrew (or Aramaic) source and English side by side; hebrew or english: one side only. |
| `max_segments` | number | No | At most this many segments; a whole book or tractate is cut here with truncated true. |
| `ref` | string | Yes | A Sefaria ref, in Sefaria's own syntax: Genesis 1:1, Gen. 1:1-3, Exodus 20, Psalms 23, Berakhot 2a, Mishnah Berakhot 1:1, Rashi on Genesis 1:1, Mishneh Torah, Foundations of the Torah 1:1. |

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
  "he_book": "רש\"י על בראשית",
  "he_ref": "רש\"י על בראשית א׳:א׳",
  "next_ref": "Rashi on Genesis 1:2",
  "observed_at_ms": 1798437611862,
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
| `ref` | The standard citation reference string for the requested passage. |
| `he_ref` | The Hebrew-script citation reference string for the requested passage. |
| `attribution` | A ready-to-use citation string listing the work, publication details, and licenses for the included texts. |
| `segments[].ref` | The exact sub-reference identifying this specific verse or comment segment. |
| `segments[].hebrew` | The Hebrew or Aramaic source text for the segment, stripped of HTML formatting. |
| `segments[].english` | The English translation for the segment, stripped of HTML formatting. |
| `versions.english.license` | The copyright license governing the English translation, such as Public Domain. |
| `versions.english.version_title` | The full title of the translation edition used for the English text. |
| `truncated` | A boolean indicating whether the result set was cut short by the max_segments limit. |
| `withheld` | An array listing any requested language editions omitted due to restrictive commercial licensing, including the reason. |

### Notes

- The `ref` parameter accepts Sefaria reference syntax, including standard abbreviations (e.g., 'Gen. 1:1-3', 'Berakhot 2a', 'Exodus 20').
- Texts without a commercially compatible license (Public Domain, CC0, CC-BY, or CC-BY-SA) return null for that language and are documented under `withheld`.
- Use `max_segments` to limit response size; when a long passage exceeds this threshold, `truncated` is set to true.
- To analyze commentator metadata and historical eras, use [sefaria/get-commentary](get-commentary.md), or discover cross-references using [sefaria/get-links](get-links.md).
- Data comes from Sefaria and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sefaria/get-text.json`](../../../catalog/models/sefaria/get-text.json) · Store page: https://www.sandbase.ai/model/sefaria/get-text
