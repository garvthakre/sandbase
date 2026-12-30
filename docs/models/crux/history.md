# Chrome UX Report History API: pricing, parameters and code examples

`crux/history` · data API · Chrome UX Report · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/chrome-ux-report.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=crux%2Fhistory#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Weekly trend of real-user Core Web Vitals for a website origin or page URL from the Chrome UX Report History API: p75 LCP, INP, CLS, FCP, and TTFB per week, each rated against their thresholds, plus unrated RTT and…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=crux%2Fhistory#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=crux%2Fhistory#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "crux/history", "origin": "https://www.google.com"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('crux/history', {'origin': 'https://www.google.com'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("crux/history", {
  "origin": "https://www.google.com"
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
	result, err := c.Run(ctx, "crux/history", sandbase.Params{
		"origin": "https://www.google.com",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/crux/history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | One page URL, for example https://www.example.com/pricing. Provide origin or url, not both.  |
| `origin` | string |  | Whole-site origin, scheme and host only, for example https://www.example.com. Provide origin or url, not both.  |
| `metrics` | array |  | Metrics to return. Omit for every available metric, which also adds the form_factors device split. Use round_trip_time for network latency; CrUX has no connection-type filter.  |
| `formFactor` | string |  | Device class: PHONE, DESKTOP, or TABLET. Omit to aggregate across all devices.  |
| `collectionPeriodCount` | number |  | Weekly collection periods to return, oldest first. Each is a trailing 28-day window; default 25, maximum 40.  |

## Details

This API returns weekly historical trends of real-user Core Web Vitals and performance metrics from the Chrome UX Report for an origin or specific URL. It reports 75th percentile values, threshold assessments, device splits, and navigation type distributions across consecutive 28-day rolling collection windows. Requests require either an origin or page URL, with optional parameters to filter by device class, specific metrics, or historical period count.

### Use cases

- Track whether a website's Core Web Vitals pass rates improve or regress following site deployments.
- Monitor weekly 75th percentile trends for metrics like Largest Contentful Paint (LCP) and Interaction to Next Paint (INP).
- Analyze changes in user device distributions and back-forward cache adoption over time.
- Isolate mobile versus desktop user experience trends to diagnose device-specific performance bottlenecks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/crux/history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"origin": "https://www.google.com"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `origin` | string | No | Whole-site origin, scheme and host only, for example https://www.example.com. Provide origin or url, not both. |
| `url` | string | No | One page URL, for example https://www.example.com/pricing. Provide origin or url, not both. |
| `formFactor` | string | No | Device class: PHONE, DESKTOP, or TABLET. Omit to aggregate across all devices. |
| `metrics` | array<string> | No | Metrics to return. Omit for every available metric, which also adds the form_factors device split. Use round_trip_time for network latency; CrUX has no connection-type filter. |
| `collectionPeriodCount` | number | No | Weekly collection periods to return, oldest first. Each is a trailing 28-day window; default 25, maximum 40. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": {
    "license": "CC BY 4.0",
    "license_url": "https://creativecommons.org/licenses/by/4.0/",
    "name": "Chrome UX Report",
    "notice": "Chrome UX Report data by Google, licensed under CC BY 4.0.",
    "publisher": "Google",
    "source_url": "https://developer.chrome.com/docs/crux"
  },
  "collection_periods": [
    {
      "first_date": "2026-06-14",
      "last_date": "2026-07-11"
    }
  ],
  "core_web_vitals": [
    {
      "assessed": [
        "lcp"
      ],
      "last_date": "2026-07-11",
      "passes": true
    }
  ],
  "fractions": {
    "experimental_navigation_types_with_softnavs": {
      "back_forward": [
        null
      ],
      "back_forward_cache": [
        null
      ],
      "navigate": [
        null
      ],
      "navigate_cache": [
        null
      ],
      "prerender": [
        null
      ],
      "reload": [
        null
      ],
      "restore": [
        null
      ],
      "soft_navigate": [
        null
      ]
    },
    "form_factors": {
      "desktop": [
        0.2643
      ],
      "phone": [
        0.7223
      ],
      "tablet": [
        0.0133
      ]
    },
    "largest_contentful_paint_resource_type": {
      "image": [
        0.4159
      ],
      "text": [
        0.5841
      ]
    },
    "navigation_types": {
      "back_forward": [
        0.0678
      ],
      "back_forward_cache": [
        0.1674
      ],
      "navigate": [
        0.6706
      ],
      "navigate_cache": [
        0.0005
      ],
      "prerender": [
        0.0241
      ],
      "reload": [
        0.0677
      ],
      "restore": [
        0.0019
      ]
    }
  },
  "metrics": [
    {
      "good_max": null,
      "id": null,
      "metric": "experimental_largest_contentful_paint_with_softnavs",
      "poor_over": null,
      "unit": "ms",
      "weeks": [
        {
          "last_date": "2026-07-11",
          "p75": null,
          "rating": null
        }
      ]
    }
  ],
  "target": {
    "form_factor": "ALL",
    "normalized_url": null,
    "origin": "https://www.google.com",
    "url": null
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `collection_periods[].first_date` | The start date of the rolling 28-day collection period in YYYY-MM-DD format. |
| `collection_periods[].last_date` | The end date of the rolling 28-day collection period in YYYY-MM-DD format. |
| `core_web_vitals[].passes` | A boolean indicating whether all assessed Core Web Vitals met passing thresholds during the collection window ending on last_date. |
| `fractions.form_factors.phone[]` | The decimal share of total traffic originating from phone devices for each collection period in chronological order. |
| `metrics[].metric` | The name of the evaluated performance metric or diagnostic timing breakdown. |
| `metrics[].unit` | The unit of measurement for the metric, such as milliseconds (ms). |
| `metrics[].weeks[].p75` | The 75th percentile value recorded for the metric in that week, or null if data volume was insufficient. |
| `metrics[].weeks[].rating` | The threshold rating for the metric's p75 score, or null if unrated or lacking data. |

### Notes

- Specify either origin (scheme and host only) or url, but not both.
- Each collection period is a trailing 28-day rolling window; collectionPeriodCount defaults to 25 and has a maximum limit of 40 weeks.
- Weeks without sufficient real-user measurement volume will return null for both p75 and rating.
- For the latest single-window assessment instead of multi-week historical series, use [crux/current](current.md).
- Data comes from Chrome UX Report and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/crux/history.json`](../../../catalog/models/crux/history.json) · Store page: https://www.sandbase.ai/model/crux/history
