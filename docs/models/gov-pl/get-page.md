# Gov.pl Page Content API: pricing, parameters and code examples

`gov-pl/get-page` · data API · Gov.pl · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gov-pl.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gov-pl%2Fget-page#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full text, publication date, summary, and links of a specific gov.pl page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gov-pl%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gov-pl%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gov-pl/get-page", "url": "https://www.gov.pl/web/cyfryzacja"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gov-pl/get-page', {'url': 'https://www.gov.pl/web/cyfryzacja'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gov-pl/get-page", {
  "url": "https://www.gov.pl/web/cyfryzacja"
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
	result, err := c.Run(ctx, "gov-pl/get-page", sandbase.Params{
		"url": "https://www.gov.pl/web/cyfryzacja",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gov-pl/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full gov.pl page URL (e.g. 'https://www.gov.pl/web/cyfryzacja/...') or relative path ('/web/...').  |

## Details

This API retrieves the extracted text, metadata, and embedded links of a specific Polish government (gov.pl) web page. It requires either a full gov.pl URL or a relative site path as input.

### Use cases

- Extract the full text and summary of a published ministry bulletin or public notice.
- Track official publication dates for policy announcements and regulatory updates.
- Collect outbound links and related news articles referenced on a gov.pl landing page.
- Retrieve official department introductions and unit identifiers for administrative research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gov-pl/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.gov.pl/web/cyfryzacja"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full gov.pl page URL (e.g. 'https://www.gov.pl/web/cyfryzacja/...') or relative path ('/web/...'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content": "1000 dni Strategia Cyfryzacji Centrum Walki z Dezinformacją Aktualności zobacz wszystkie 23.12.2026 Od sieci telekomunikacyjnych po automaty paczkowe – nowe ...",
  "intro": "Wicepremier, Minister cyfryzacji, Pełnomocnik Rządu ds. Cyberbezpieczeństwa",
  "links": [
    {
      "text": "zobacz wszystkie",
      "url": "https://www.gov.pl/web/cyfryzacja/wiadomosci"
    }
  ],
  "path": "/web/cyfryzacja",
  "published_date": "23.12.2026",
  "source_url": "https://www.gov.pl/web/cyfryzacja",
  "title": "Aktualności",
  "unit": "cyfryzacja"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `content` | Plain text body extracted from the target gov.pl page. |
| `intro` | Introductory summary, subtitle, or official role description displayed on the page. |
| `links` | List of hyperlinks found within the page content. |
| `links[].text` | Visible anchor text for the link. |
| `links[].url` | Full destination URL for the link. |
| `path` | Relative path of the page on the gov.pl domain. |
| `published_date` | Publication date of the page content in DD.MM.YYYY format. |
| `source_url` | Full canonical URL of the retrieved page. |
| `title` | Title heading of the page section or article. |
| `unit` | Slug or identifier of the government department or ministry hosting the page. |

### Notes

- The `url` parameter accepts both full URLs (e.g., 'https://www.gov.pl/web/cyfryzacja') and relative paths (e.g., '/web/cyfryzacja').
- Dates in the `published_date` field are formatted as day, month, and year separated by periods (DD.MM.YYYY).
- To find relevant page URLs across government portals, use [gov-pl/search](search.md) or list department units via [gov-pl/list-ministries](list-ministries.md).
- Data comes from Gov.pl and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gov-pl/get-page.json`](../../../catalog/models/gov-pl/get-page.json) · Store page: https://www.sandbase.ai/model/gov-pl/get-page
