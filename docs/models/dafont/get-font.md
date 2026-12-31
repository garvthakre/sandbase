# DaFont Font Details API: pricing, parameters and code examples

`dafont/get-font` · data API · DaFont · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dafont.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dafont%2Fget-font#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Pull font metadata, licensing terms, download URLs, archive contents, and download statistics from DaFont by passing a font slug or full page URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dafont%2Fget-font#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dafont%2Fget-font#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dafont/get-font", "slug": "roboto"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dafont/get-font', {'slug': 'roboto'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dafont/get-font", {
  "slug": "roboto"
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
	result, err := c.Run(ctx, "dafont/get-font", sandbase.Params{
		"slug": "roboto",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dafont/get-font` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full DaFont font URL (e.g. 'https://www.dafont.com/roboto.font').  |
| `slug` | string |  | Font slug without .font suffix (e.g. 'roboto').  |

## Details

This API retrieves metadata, licensing details, download URLs, and archive contents for an individual font listed on DaFont. It accepts either the font slug or the full DaFont page URL as input. The response includes author profiles, total and daily download statistics, glyph counts, and character set flags.

### Use cases

- Verify whether a font license permits commercial usage before bundling it in an application.
- Retrieve the direct archive download URL and list of font files to automate font ingestion.
- Check character set compatibility by inspecting glyph count, accent support, and currency symbol availability.
- Monitor font popularity trends using total downloads and yesterday's download numbers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dafont/get-font" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "roboto"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Font slug without .font suffix (e.g. 'roboto'). |
| `url` | string | No | Full DaFont font URL (e.g. 'https://www.dafont.com/roboto.font'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "archive_size": "1466 K",
  "author": "Google Android Design",
  "author_url": "https://www.dafont.com/google-android-design.d3796",
  "author_website": "http://developer.android.com/design/style/typography.html",
  "category": "Basic",
  "comments_count": null,
  "download_url": "https://dl.dafont.com/dl/?f=roboto",
  "downloads": 11088632,
  "downloads_yesterday": 804,
  "file_count": 16,
  "files": [
    "Roboto-Thin.ttf"
  ],
  "first_seen": "April 19, 2012",
  "glyph_count": 1037,
  "has_accents": true,
  "has_euro": true,
  "license": "100% Free",
  "name": "Roboto",
  "slug": "roboto",
  "subcategory": "Sans serif",
  "url": "https://www.dafont.com/roboto.font"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `archive_size` | File size of the font download package as a string with unit suffix, such as '1466 K'. |
| `download_url` | Direct URL to download the compressed archive containing the font files. |
| `downloads` | Total cumulative number of downloads recorded for the font. |
| `file_count` | Total number of files bundled inside the downloadable archive. |
| `files[]` | Filename of an individual font file, such as a TTF or OTF file, contained in the archive. |
| `glyph_count` | Total count of individual characters and symbols defined in the font. |
| `has_accents` | Boolean flag indicating if the font includes accented international characters. |
| `license` | Licensing model specified for the font, such as '100% Free' or 'Free for personal use'. |

### Notes

- You can query a font using either the `slug` parameter (without the '.font' suffix) or the full DaFont `url`.
- Properties such as `comments_count` may return `null` if comments are unavailable or disabled for the font.
- To find slugs or URLs for specific fonts, use [dafont/search-fonts](search-fonts.md) or [dafont/browse-fonts](browse-fonts.md).
- Data comes from DaFont and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dafont/get-font.json`](../../../catalog/models/dafont/get-font.json) · Store page: https://www.sandbase.ai/model/dafont/get-font
