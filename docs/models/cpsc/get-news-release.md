# U.S. CPSC (cpsc.gov) Get News Release API: pricing, parameters and code examples

`cpsc/get-news-release` · data API · U.S. CPSC (cpsc.gov) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-s-cpsc-cpsc-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cpsc%2Fget-news-release#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read a release behind a url from list_news_releases or search_site, or a pasted cpsc.gov/Newsroom/News-Releases/...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cpsc%2Fget-news-release#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cpsc%2Fget-news-release#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cpsc/get-news-release", "url": "https://www.cpsc.gov/Newsroom/News-Releases/2027/Wrap-Up-the-Holidays-with-Safety-CPSC-Offers-Shopping-Tips-for-the-Season"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cpsc/get-news-release', {'url': 'https://www.cpsc.gov/Newsroom/News-Releases/2027/Wrap-Up-the-Holidays-with-Safety-CPSC-Offers-Shopping-Tips-for-the-Season'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cpsc/get-news-release", {
  "url": "https://www.cpsc.gov/Newsroom/News-Releases/2027/Wrap-Up-the-Holidays-with-Safety-CPSC-Offers-Shopping-Tips-for-the-Season"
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
	result, err := c.Run(ctx, "cpsc/get-news-release", sandbase.Params{
		"url": "https://www.cpsc.gov/Newsroom/News-Releases/2027/Wrap-Up-the-Holidays-with-Safety-CPSC-Offers-Shopping-Tips-for-the-Season",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cpsc/get-news-release` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Release URL on cpsc.gov or www.cpsc.gov, or just its path (/Newsroom/News-Releases/2027/...).  |

## Details

This endpoint returns the full content of a single U.S. Consumer Product Safety Commission (CPSC) news release, including its title, publication date, release number, body text, and images. It requires either a full cpsc.gov news release URL or its relative path as an input parameter.

### Use cases

- Retrieving the full narrative text of an announcement identified through [cpsc/list-news-releases](list-news-releases.md).
- Archiving official CPSC press statements and assigned release numbers for regulatory compliance tracking.
- Extracting safety tips and agency advisories to display in consumer safety dashboards.
- Ingesting detailed press releases discovered by keywords using [cpsc/search-site](search-site.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cpsc/get-news-release" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.cpsc.gov/Newsroom/News-Releases/2027/Wrap-Up-the-Holidays-with-Safety-CPSC-Offers-Shopping-Tips-for-the-Season"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Release URL on cpsc.gov or www.cpsc.gov, or just its path (/Newsroom/News-Releases/2027/...). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_text": "WASHINGTON, D.C. – As millions of Americans prepare to celebrate the holidays, the U.S. Consumer Product Safety Commission (CPSC) is reminding families that ...",
  "images": [],
  "node_id": 67869,
  "observed_at_ms": 1798442810894,
  "release_date": "2026-12-03",
  "release_number": "27-120",
  "source_url": "https://www.cpsc.gov/Newsroom/News-Releases/2027/Wrap-Up-the-Holidays-with-Safety-CPSC-Offers-Shopping-Tips-for-the-Season",
  "title": "Wrap Up the Holidays with Safety: CPSC Offers Shopping Tips for the Season"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The headline of the news release. |
| `release_number` | The official agency-assigned identifier for the news release, such as '27-120'. |
| `release_date` | The publication date of the release in YYYY-MM-DD format. |
| `body_text` | The complete textual content of the news release. |
| `images` | A list of image assets attached to or embedded within the release. |
| `node_id` | The internal CPSC content management system node identifier. |
| `source_url` | The canonical URL of the release page on cpsc.gov. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the data was retrieved. |

### Notes

- The `url` parameter accepts both full URLs (beginning with `https://www.cpsc.gov/`) and relative paths (such as `/Newsroom/News-Releases/2027/...`).
- Candidate release links can be retrieved using [cpsc/list-news-releases](list-news-releases.md) or [cpsc/search-site](search-site.md).
- The `images` array will be empty if the published release contains no accompanying photos or graphics.
- Data comes from U.S. CPSC (cpsc.gov) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cpsc/get-news-release.json`](../../../catalog/models/cpsc/get-news-release.json) · Store page: https://www.sandbase.ai/model/cpsc/get-news-release
