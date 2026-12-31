# Sefaria Cross References API: pricing, parameters and code examples

`sefaria/get-links` · data API · Sefaria · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sefaria.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sefaria%2Fget-links#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use to find which commentators discuss a verse, where the Talmud or Midrash cites a Bible verse, or parallel passages.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sefaria%2Fget-links#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sefaria%2Fget-links#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sefaria/get-links", "ref": "Rashi on Genesis 1:1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sefaria/get-links', {'ref': 'Rashi on Genesis 1:1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sefaria/get-links", {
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
	result, err := c.Run(ctx, "sefaria/get-links", sandbase.Params{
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

Same call via the path form: `POST /v1/api/sefaria/get-links` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ref` | string | yes | A Sefaria ref: Genesis 1:1, Exodus 20:2, Berakhot 2a. A whole chapter works but returns thousands of links.  |
| `limit` | number |  | Links per page.  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$.  |
| `category` | string |  | Only links whose source is in this Sefaria category, case-insensitive: Commentary, Quoting Commentary, Talmud, Midrash, Tanakh, Mishnah, Halakhah, Targum, Kabbalah, Chasidut, Jewish Thought, Musar, Liturgy, Responsa,…  |
| `commentator` | string |  | Only links from this commentator (Rashi), case-insensitive.  |

## Details

This API retrieves cross-references recorded by Sefaria for a given textual passage, such as related commentaries, Talmudic and Midrashic citations, and parallel verses. It requires a valid Sefaria reference string (`ref`) and accepts optional filters for category, commentator, page limit, and pagination cursor.

### Use cases

- Find all commentaries and super-commentaries connected to a specific Biblical verse.
- Identify passages across the Talmud and Midrash that quote a targeted passage.
- Discover related halakhic, Kabbalistic, or philosophical works cross-referenced to a text.
- Aggregate reference counts grouped by category or specific commentator to measure textual cross-connectivity.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sefaria/get-links" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ref": "Rashi on Genesis 1:1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Only links whose source is in this Sefaria category, case-insensitive: Commentary, Quoting Commentary, Talmud, Midrash, Tanakh, Mishnah, Halakhah, Targum, Kabbalah, Chasidut, Jewish Thought, Musar, Liturgy, Responsa, Reference. |
| `commentator` | string | No | Only links from this commentator (Rashi), case-insensitive. |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$. |
| `limit` | number | No | Links per page. |
| `ref` | string | Yes | A Sefaria ref: Genesis 1:1, Exodus 20:2, Berakhot 2a. A whole chapter works but returns thousands of links. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "category": "Quoting Commentary",
      "count": 111
    }
  ],
  "category": null,
  "commentator": null,
  "commentators": [
    {
      "count": 19,
      "name": "Siftei Chakhamim",
      "name_he": "שפתי חכמים"
    }
  ],
  "count": 50,
  "license": {
    "attribution": "Links data from Sefaria (www.sefaria.org), CC-BY",
    "name": "CC-BY",
    "url": "https://developers.sefaria.org/docs/usage-of-our-name-and-logo"
  },
  "links": [
    {
      "anchor_ref": "Rashi on Genesis 1:1:1-6:7:3",
      "category": "Musar",
      "commentator": "Shenei Luchot HaBerit",
      "commentator_he": "שני לוחות הברית",
      "composed_from": 1611,
      "composed_to": 1631,
      "has_english": false,
      "he_ref": "שני לוחות הברית, ווי העמודים א׳:ג׳",
      "index_title": "Shenei Luchot HaBerit",
      "ref": "Shenei Luchot HaBerit, Vavei HaAmudim 1:3",
      "type": null,
      "url": "https://www.sefaria.org/Shenei_Luchot_HaBerit,_Vavei_HaAmudim.1.3"
    }
  ],
  "next_cursor": "50",
  "observed_at_ms": 1798437611349,
  "ref": "Rashi on Genesis 1:1",
  "total": 274
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ref` | The normalized Sefaria reference string queried in the request. |
| `total` | The total number of links matching the query across all pages. |
| `count` | The number of links returned in the current page. |
| `next_cursor` | An opaque numeric string used as the cursor value to fetch the next page of results, or null if on the last page. |
| `categories[].category` | The Sefaria category name for cross-references, such as Commentary or Chasidut. |
| `categories[].count` | The total number of available cross-references under this specific category. |
| `commentators[].name` | The English name of a commentator linked to the requested reference. |
| `links[].ref` | The Sefaria reference identifier of the connected source text. |
| `links[].anchor_ref` | The specific segment or span of the original source reference that the link attaches to. |
| `links[].has_english` | A boolean indicating whether an English translation is available for the linked text. |

### Notes

- Paginate through result sets by supplying the `next_cursor` value into the `cursor` request parameter along with your original filter parameters.
- Broad references such as full book chapters can return thousands of links; narrow queries to specific verses or segments to reduce payload size.
- Link metadata is licensed under CC-BY, but reading the actual text content requires calling [sefaria/get-text](get-text.md), which applies version-specific licenses.
- Data comes from Sefaria and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sefaria/get-links.json`](../../../catalog/models/sefaria/get-links.json) · Store page: https://www.sandbase.ai/model/sefaria/get-links
