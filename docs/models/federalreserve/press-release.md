# Federal Reserve Board Press Release API: pricing, parameters and code examples

`federalreserve/press-release` · data API · Federal Reserve Board · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-reserve-board.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=federalreserve%2Fpress-release#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read the text of an FOMC statement, enforcement action or other announcement whose slug came from `press_releases`, `fomc_meetings` or a pasted URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=federalreserve%2Fpress-release#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=federalreserve%2Fpress-release#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "federalreserve/press-release", "slug": "monetary20260916a"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('federalreserve/press-release', {'slug': 'monetary20260916a'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("federalreserve/press-release", {
  "slug": "monetary20260916a"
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
	result, err := c.Run(ctx, "federalreserve/press-release", sandbase.Params{
		"slug": "monetary20260916a",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/federalreserve/press-release` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Press release slug such as monetary20260916a or orders20260922a, or a pasted https://www.federalreserve.gov/newsevents/pressreleases/{slug}.htm URL.  |

## Details

Returns the parsed content of an individual Federal Reserve Board press release, including its headline, release time, body text, embedded links, and PDF attachment URL. It requires either a press release slug or a full press release URL as input.

### Use cases

- Extracting the complete text of FOMC rate decisions for automated text analysis or record-keeping.
- Retrieving regulatory enforcement actions and links to their associated legal order PDFs.
- Fetching announcement details after discovering a slug through the [federalreserve/press-releases](press-releases.md) endpoint.
- Checking the official release time and last-updated date for past Federal Reserve policy statements.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/federalreserve/press-release" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "monetary20260916a"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | Yes | Press release slug such as monetary20260916a or orders20260922a, or a pasted https://www.federalreserve.gov/newsevents/pressreleases/{slug}.htm URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date": "September 16, 2026",
  "kind": "press_release",
  "last_update": "September 16, 2026",
  "links": [
    {
      "text": "Implementation Note issued September 16, 2026",
      "url": "https://www.federalreserve.gov/newsevents/pressreleases/monetary20260916a1.htm"
    }
  ],
  "observed_at_ms": 1798474860590,
  "pdf_url": "https://www.federalreserve.gov/monetarypolicy/files/monetary20260916a1.pdf",
  "release_time": "2:00 p.m. EDT",
  "slug": "monetary20260916a",
  "text": "The Federal Open Market Committee approved the following statement for release by a 12 – 0 vote:\n\nThe Committee decided to raise the target range for the fed...",
  "title": "Federal Reserve issues FOMC statement",
  "url": "https://www.federalreserve.gov/newsevents/pressreleases/monetary20260916a.htm"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | Headline of the press release. |
| `date` | Publication date displayed on the release, formatted as Month Day, Year. |
| `release_time` | Official release time including timezone, such as '2:00 p.m. EDT'. |
| `text` | Full plain text of the press release body, separated with newline characters per paragraph. |
| `pdf_url` | Direct URL to the downloadable PDF version of the press release or statement. |
| `links[].text` | Anchor text of a hyperlink contained within the body text. |
| `links[].url` | Target URL of an embedded link found in the body text. |
| `last_update` | Date the page was last modified on the Federal Reserve website. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the page data was recorded. |

### Notes

- The `slug` parameter accepts either an alphanumeric slug (like `monetary20260916a`) or a full URL path ending in `.htm`.
- If the provided slug does not correspond to an existing press release, the endpoint returns a `not_found` error (HTTP 404).
- You can retrieve valid slugs by querying [federalreserve/press-releases](press-releases.md) or [federalreserve/fomc-meetings](fomc-meetings.md).
- Data comes from Federal Reserve Board and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/federalreserve/press-release.json`](../../../catalog/models/federalreserve/press-release.json) · Store page: https://www.sandbase.ai/model/federalreserve/press-release
