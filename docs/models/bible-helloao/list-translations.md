# Free Use Bible API List Translations API: pricing, parameters and code examples

`bible-helloao/list-translations` · data API · Free Use Bible API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/free-use-bible-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bible-helloao%2Flist-translations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the translation id for a language or a named version before get_passage, or check which public-domain Bibles exist in a language.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bible-helloao%2Flist-translations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bible-helloao%2Flist-translations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bible-helloao/list-translations", "query": "KJV"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bible-helloao/list-translations', {'query': 'KJV'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bible-helloao/list-translations", {
  "query": "KJV"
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
	result, err := c.Run(ctx, "bible-helloao/list-translations", sandbase.Params{
		"query": "KJV",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bible-helloao/list-translations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Translations per page, default 50.  |
| `query` | string |  | Case-insensitive text in the id, name, English name or short name (KJV, King James, Berean).  |
| `cursor` | string |  | next_cursor from the previous page.  |
| `language` | string |  | ISO 639-3 code (eng, spa), two-letter code (en, es) or language name in English or as the language writes it (Spanish, English).  |
| `include_noncommercial` | boolean |  | Also list translations licensed for non-commercial use only (get_passage still refuses them).  |

## Details

This API returns a list of available Bible translations, including version identifiers, structural counts, and license permissions. It accepts optional filters for language, search keywords, pagination limits, and an option to include non-commercial versions.

### Use cases

- Find the translation identifier required to fetch scripture via the get-passage endpoint.
- Check whether a specific language has public-domain or commercially usable Bible translations available.
- Display a searchable dropdown menu of supported Bible versions in an application.
- Verify licensing terms, attribution requirements, and derivative use rules before serving text.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bible-helloao/list-translations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "KJV"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from the previous page. |
| `include_noncommercial` | boolean | No | Also list translations licensed for non-commercial use only (get_passage still refuses them). |
| `language` | string | No | ISO 639-3 code (eng, spa), two-letter code (en, es) or language name in English or as the language writes it (Spanish, English). |
| `limit` | number | No | Translations per page, default 50. |
| `query` | string | No | Case-insensitive text in the id, name, English name or short name (KJV, King James, Berean). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 3,
  "next_cursor": null,
  "observed_at_ms": 1798442361646,
  "source_url": "https://bible.helloao.org/api/available_translations.json",
  "translations": [
    {
      "english_name": "KJV Cambridge Paragraph",
      "id": "eng_cpb",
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
        "url": "https://ebible.org/Scriptures/details.php?id=engkjvcpb"
      },
      "name": "KJV Cambridge Paragraph Bible",
      "number_of_books": 66,
      "short_name": "KJVCP",
      "text_direction": "ltr",
      "total_chapters": 1189,
      "total_verses": 31102,
      "website": "https://ebible.org/Scriptures/details.php?id=engkjvcpb"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of translation records returned in the current page. |
| `next_cursor` | The cursor string to pass into subsequent requests to retrieve the next page of results, or null if no further pages exist. |
| `translations[].id` | The unique identifier of the translation, used as an input parameter for endpoints like get-passage. |
| `translations[].name` | The full name of the Bible translation in its native script or primary title format. |
| `translations[].language` | The three-letter ISO 639-3 language code for the translation. |
| `translations[].license.commercial_use_allowed` | A boolean indicating whether the translation license permits commercial use. |
| `translations[].license.public_domain` | A boolean indicating whether the translation is in the public domain. |
| `translations[].number_of_books` | The total count of distinct biblical books included in this version. |
| `translations[].total_verses` | The total number of verses contained across all books in this translation. |
| `translations[].text_direction` | The reading direction of the text, such as 'ltr' (left-to-right) or 'rtl' (right-to-left). |

### Notes

- The language filter accepts ISO 639-3 three-letter codes (e.g., 'eng'), two-letter codes (e.g., 'en'), or localized language names.
- Translations filtered out for non-commercial licensing can be viewed by setting include_noncommercial to true, though [bible-helloao/get-passage](get-passage.md) will not serve text for them.
- Pagination uses cursor-based navigation with next_cursor and supports configuring the page size using the limit parameter (default 50).
- Data comes from Free Use Bible API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bible-helloao/list-translations.json`](../../../catalog/models/bible-helloao/list-translations.json) · Store page: https://www.sandbase.ai/model/bible-helloao/list-translations
