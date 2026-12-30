# Bible Hub List Commentaries API: pricing, parameters and code examples

`biblehub/list-commentaries` · data API · Bible Hub · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bible-hub.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=biblehub%2Flist-commentaries#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover the commentary ids for get_commentary, see who covers a chapter (Spurgeon's Treasury of David covers Psalms only, Keil-Delitzsch the Old Testament), or check a work's licence before quoting it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=biblehub%2Flist-commentaries#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=biblehub%2Flist-commentaries#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "biblehub/list-commentaries", "reference": "John 3"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('biblehub/list-commentaries', {'reference': 'John 3'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("biblehub/list-commentaries", {
  "reference": "John 3"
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
	result, err := c.Run(ctx, "biblehub/list-commentaries", sandbase.Params{
		"reference": "John 3",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/biblehub/list-commentaries` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `book` | string |  | Book name, abbreviation or USFM code; use with chapter instead of reference.  |
| `chapter` | number |  | Chapter number, with book.  |
| `reference` | string |  | A chapter, e.g. "John 3", "Ps 23", "1 Cor 13" (a verse such as "John 3:16" also works). Use this or book with chapter.  |

## Details

This API returns the list of Bible commentaries available on Bible Hub for a given chapter, along with metadata such as author details, publication years, biblical scope, and copyright licensing. Queries require either a combined `reference` string or a distinct `book` identifier and `chapter` number.

### Use cases

- Discover valid commentary IDs to use in the commentary filter of [biblehub/get-verse-commentaries](get-verse-commentaries.md).
- Check whether a specific commentary covers an entire testament or only specific books.
- Verify the copyright license and public domain status of a commentary before republishing its text.
- Retrieve direct web links to Bible Hub chapter-level commentary pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/biblehub/list-commentaries" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"reference": "John 3"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `book` | string | No | Book name, abbreviation or USFM code; use with chapter instead of reference. |
| `chapter` | number | No | Chapter number, with book. |
| `reference` | string | No | A chapter, e.g. "John 3", "Ps 23", "1 Cor 13" (a verse such as "John 3:16" also works). Use this or book with chapter. |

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
      "author": "Henry Alford (1810-1871)",
      "chapter_url": "https://biblehub.com/commentaries/alford/john/3.htm",
      "id": "alford",
      "license": "public_domain",
      "name": "Alford's Greek Testament",
      "published": "1849-1861",
      "scope": "New Testament",
      "served": true
    }
  ],
  "observed_at_ms": 1798442913482,
  "reference": "John 3",
  "source": {
    "name": "Bible Hub",
    "terms_url": "https://biblehub.com/terms.htm",
    "url": "https://biblehub.com/"
  },
  "url": "https://biblehub.com/commentaries/john/3-1.htm"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `book.id` | Standard USFM identifier for the Bible book, such as JHN. |
| `chapter` | Chapter number evaluated in the query. |
| `commentaries[].id` | Unique slug identifier for the commentary, used as an input parameter in other endpoints. |
| `commentaries[].name` | Full title of the commentary work. |
| `commentaries[].author` | Author name and lifespan years. |
| `commentaries[].license` | Copyright license classification, such as public_domain. |
| `commentaries[].scope` | Biblical coverage range of the commentary, such as New Testament or Old and New Testaments. |
| `commentaries[].served` | Boolean indicating whether this service delivers the full text for this commentary. |
| `commentaries[].chapter_url` | Web URL pointing to the chapter's commentary page on Bible Hub. |
| `observed_at_ms` | Unix timestamp in milliseconds when the record was observed. |

### Notes

- Specify the target chapter using either `reference` (e.g., "John 3") or both `book` and `chapter`.
- Verse-level references (such as "John 3:16") are accepted in `reference` and resolve to the parent chapter.
- Queries for nonexistent books or chapters return a `not_found` response.
- Commentary IDs from `commentaries[].id` can be passed into [biblehub/get-verse-commentaries](get-verse-commentaries.md) to restrict commentary retrieval.
- Data comes from Bible Hub and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/biblehub/list-commentaries.json`](../../../catalog/models/biblehub/list-commentaries.json) · Store page: https://www.sandbase.ai/model/biblehub/list-commentaries
