# ONS Release API: pricing, parameters and code examples

`ons-gov-uk/release` · data API · ONS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ons.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ons-gov-uk%2Frelease#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After `search_releases`, for the full record of a release and the links to its outputs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ons-gov-uk%2Frelease#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ons-gov-uk%2Frelease#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ons-gov-uk/release", "slug": "consumerpriceinflationukoctober2026"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ons-gov-uk/release', {'slug': 'consumerpriceinflationukoctober2026'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ons-gov-uk/release", {
  "slug": "consumerpriceinflationukoctober2026"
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
	result, err := c.Run(ctx, "ons-gov-uk/release", sandbase.Params{
		"slug": "consumerpriceinflationukoctober2026",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ons-gov-uk/release` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A https://www.ons.gov.uk/releases/<slug> URL instead of `slug`.  |
| `slug` | string |  | The last path segment of /releases/<slug>, e.g. consumerpriceinflationuknovember2026. Pattern: ^[a-z0-9]{3,200}$.  |

## Details

This endpoint returns the complete release calendar entry for an Office for National Statistics (ONS) publication, including publication status, release timestamps, contact details, and associated documents. It requires either the release URL slug or the full release page URL.

### Use cases

- Confirm whether an upcoming statistical release has been published, cancelled, or rescheduled.
- Retrieve the direct URLs and summaries for statistical bulletins and datasets linked to a release.
- Locate the contact information for the team responsible for a specific statistical output.
- Check the scheduled date for the next release in a recurring statistical series.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ons-gov-uk/release" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "consumerpriceinflationukoctober2026"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | The last path segment of /releases/<slug>, e.g. consumerpriceinflationuknovember2026. Pattern: ^[a-z0-9]{3,200}$. |
| `url` | string | No | A https://www.ons.gov.uk/releases/<slug> URL instead of `slug`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cancellation_notice": [],
  "cancelled": false,
  "contact": {
    "email": "cpi@ons.gov.uk",
    "name": "Consumer Price Inflation team",
    "telephone": "+44 1633 456900, or 0808 196 1267 for recorded message"
  },
  "date_changes": [],
  "finalised": true,
  "national_statistic": true,
  "next_release": "16 December 2026",
  "observed_at_ms": 1798477824713,
  "provisional_date": null,
  "published": true,
  "related_api_datasets": [],
  "related_datasets": [
    {
      "summary": "This dataset provides researchers with access to the detailed underlying data used in the production of consumer prices indices. The figures are provided for...",
      "title": "Consumer price inflation consumption segment indices and price quotes",
      "uri": "/economy/inflationandpriceindices/datasets/consumerpriceindicescpiandretailpricesindexrpiitemindicesandpricequotes",
      "url": "https://www.ons.gov.uk/economy/inflationandpriceindices/datasets/consumerpriceindicescpiandretailpricesindexrpiitemindicesandpricequotes"
    }
  ],
  "related_documents": [
    {
      "summary": "Price indices, percentage changes, and weights for the different measures of consumer price inflation.",
      "title": "Consumer price inflation, UK: October 2026",
      "uri": "/economy/inflationandpriceindices/bulletins/consumerpriceinflation/october2026",
      "url": "https://www.ons.gov.uk/economy/inflationandpriceindices/bulletins/consumerpriceinflation/october2026"
    }
  ],
  "related_methodology": [],
  "release_date": "2026-11-18T07:00:00.000Z",
  "slug": "consumerpriceinflationukoctober2026",
  "source_url": "https://www.ons.gov.uk/releases/consumerpriceinflationukoctober2026/data",
  "summary": "Price indices percentage changes and weights for the different measures of consumer price inflation. Consumer prices consumption segment indices and price qu...",
  "summary_html": "<p>Price indices percentage changes and weights for the different measures of consumer price inflation.</p>\n<p><a href=https://www.ons.gov.uk/economy/inflati...",
  "title": "Consumer price inflation, UK: October 2026",
  "uri": "/releases/consumerpriceinflationukoctober2026",
  "url": "https://www.ons.gov.uk/releases/consumerpriceinflationukoctober2026",
  "welsh_statistic": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The official title of the statistical release. |
| `release_date` | The ISO 8601 UTC timestamp of the scheduled or actual release time. |
| `published` | A boolean indicating whether the release has been published. |
| `cancelled` | A boolean indicating whether the release was cancelled. |
| `contact.email` | The email address for the ONS statistical team responsible for the release. |
| `next_release` | The expected date or period of the subsequent release in the series, as text. |
| `related_datasets[].url` | The full URL to an underlying dataset associated with this release. |
| `related_documents[].uri` | The relative site path to a related bulletin or document. |
| `observed_at_ms` | The Unix epoch time in milliseconds when the data snapshot was recorded. |

### Notes

- Identify the release by passing either `slug` (matching `^[a-z0-9]{3,200}$`) or `url` containing the full release URL.
- Use [ons-gov-uk/search-releases](search-releases.md) to discover valid release slugs before querying this endpoint.
- Collections like `date_changes`, `cancellation_notice`, and `related_api_datasets` return empty arrays when no entries or modifications apply.
- Data comes from ONS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ons-gov-uk/release.json`](../../../catalog/models/ons-gov-uk/release.json) · Store page: https://www.sandbase.ai/model/ons-gov-uk/release
