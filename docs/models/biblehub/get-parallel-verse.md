# Bible Hub Get Parallel Verse API: pricing, parameters and code examples

`biblehub/get-parallel-verse` · data API · Bible Hub · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bible-hub.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=biblehub%2Fget-parallel-verse#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Compare wordings of a verse across translations, quote a verse in a specific public-domain translation, or show how older English Bibles rendered it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=biblehub%2Fget-parallel-verse#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=biblehub%2Fget-parallel-verse#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "biblehub/get-parallel-verse", "reference": "John 3:16"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('biblehub/get-parallel-verse', {'reference': 'John 3:16'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("biblehub/get-parallel-verse", {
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
	result, err := c.Run(ctx, "biblehub/get-parallel-verse", sandbase.Params{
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

Same call via the path form: `POST /v1/api/biblehub/get-parallel-verse` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `book` | string |  | Book name, abbreviation or USFM code (John, Jn, JHN, 1 Corinthians, Song of Songs); use with chapter and verse instead of reference.  |
| `verse` | number |  | Verse number, with book and chapter.  |
| `chapter` | number |  | Chapter number, with book.  |
| `reference` | string |  | One verse: book name or abbreviation, chapter and verse, e.g. "John 3:16", "Jn 3:16", "Ps 23:1", "1 Cor 13:4", "Jude 3". Use this or book with chapter and verse.  |
| `translations` | array |  | Only these translations, by id or name: kjv, bsb, asv, web, dbt (Darby), ylt, drb (Douay-Rheims), geneva, tyndale, jps, sep (Brenton), "Young's Literal Translation".  |

## Details

This API retrieves a single Bible verse rendered across all public-domain translations available on Bible Hub, including modern public-domain versions and historical English texts. It requires either a unified reference string or separate book, chapter, and verse parameters, with an optional filter for specific translation identifiers. Copyrighted translations are excluded from results and cataloged separately in the response.

### Use cases

- Display side-by-side translation differences for a target verse in a Bible study tool.
- Retrieve copyright-free Scripture quotations in translations like the Berean Standard Bible or King James Version for automated publication.
- Examine early modern English phrasing of a passage using historical texts such as Tyndale, Coverdale, or the Geneva Bible.
- Provide adjacent verse navigation links for scripture reading interfaces.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/biblehub/get-parallel-verse" \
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
| `reference` | string | No | One verse: book name or abbreviation, chapter and verse, e.g. "John 3:16", "Jn 3:16", "Ps 23:1", "1 Cor 13:4", "Jude 3". Use this or book with chapter and verse. |
| `translations` | array<string> | No | Only these translations, by id or name: kjv, bsb, asv, web, dbt (Darby), ylt, drb (Douay-Rheims), geneva, tyndale, jps, sep (Brenton), "Young's Literal Translation". |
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
  "next": "John 3:17",
  "observed_at_ms": 1798442907108,
  "omitted": [
    {
      "id": "niv",
      "license": "copyrighted",
      "name": "New International Version",
      "reason": "copyrighted work; not served"
    }
  ],
  "previous": "John 3:15",
  "reference": "John 3:16",
  "source": {
    "name": "Bible Hub",
    "terms_url": "https://biblehub.com/terms.htm",
    "url": "https://biblehub.com/"
  },
  "translations": [
    {
      "id": "bsb",
      "license": "public_domain",
      "license_note": "Dedicated to the public domain on 2023-04-30 (berean.bible/terms.htm).",
      "name": "Berean Standard Bible",
      "published": "2016-2022",
      "text": "For God so loved the world that He gave His one and only Son, that everyone who believes in Him shall not perish but have eternal life.",
      "url": "https://biblehub.com/bsb/john/3.htm"
    }
  ],
  "url": "https://biblehub.com/parallel/john/3-16.htm",
  "verse": 16
}
```

### Response fields

| Field | Meaning |
|---|---|
| `reference` | The normalized reference string of the requested verse, such as 'John 3:16'. |
| `book.id` | The standard 3-letter USFM book code, such as 'JHN'. |
| `translations[].id` | The short identifier code for the Bible translation, such as 'bsb' or 'kjv'. |
| `translations[].text` | The complete verse text rendered in the specific translation. |
| `translations[].license_note` | Legal notes and dates explaining the public domain status of the translation. |
| `omitted[].name` | The display name of a translation excluded from the results due to active copyright. |
| `next` | The reference string for the immediately following verse in canonical order. |
| `previous` | The reference string for the immediately preceding verse in canonical order. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the data was retrieved. |

### Notes

- Pass a target verse using either the `reference` string (e.g., 'Ps 23:1') or by specifying `book`, `chapter`, and `verse` fields.
- Requesting only copyrighted translations results in an `invalid_input` error, and requesting a non-existent chapter or verse returns `not_found`.
- To read verse-by-verse historical notes alongside these parallel texts, query [biblehub/get-verse-commentaries](get-verse-commentaries.md).
- Data comes from Bible Hub and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/biblehub/get-parallel-verse.json`](../../../catalog/models/biblehub/get-parallel-verse.json) · Store page: https://www.sandbase.ai/model/biblehub/get-parallel-verse
