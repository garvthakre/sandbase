# Chrome UX Report Current API: pricing, parameters and code examples

`crux/current` · data API · Chrome UX Report · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/chrome-ux-report.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=crux%2Fcurrent#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Real-user Core Web Vitals from Chrome users for a website origin or a single page URL: p75 LCP, INP, CLS, FCP, and TTFB, each rated good, needs improvement, or poor against their thresholds, plus unrated network round…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=crux%2Fcurrent#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=crux%2Fcurrent#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "crux/current", "origin": "https://www.google.com"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('crux/current', {'origin': 'https://www.google.com'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("crux/current", {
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
	result, err := c.Run(ctx, "crux/current", sandbase.Params{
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

Same call via the path form: `POST /v1/api/crux/current` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | One page URL, for example https://www.example.com/pricing. Provide origin or url, not both.  |
| `origin` | string |  | Whole-site origin, scheme and host only, for example https://www.example.com. Provide origin or url, not both.  |
| `metrics` | array |  | Metrics to return. Omit for every available metric, which also adds the form_factors device split. Use round_trip_time for network latency; CrUX has no connection-type filter.  |
| `formFactor` | string |  | Device class: PHONE, DESKTOP, or TABLET. Omit to aggregate across all devices.  |

## Details

This API returns real-user Core Web Vitals and performance metrics from the Chrome UX Report across a trailing 28-day window. It accepts either a full site origin or a single page URL as the target. Requests can optionally be filtered by device form factor and specific metric names.

### Use cases

- Checking whether a domain or URL passes Google's Core Web Vitals assessment.
- Measuring 75th percentile values for metrics like LCP, INP, and CLS split by device type.
- Auditing the distribution of visits falling into good, needs improvement, and poor thresholds.
- Analyzing user navigation patterns, such as back-forward cache usage and prerender rates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/crux/current" \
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
  "collection_period": {
    "first_date": "2026-11-29",
    "last_date": "2026-12-26"
  },
  "core_web_vitals": {
    "assessed": [
      "lcp"
    ],
    "passes": true
  },
  "fractions": {
    "experimental_navigation_types_with_softnavs": {
      "back_forward": 0.0515,
      "back_forward_cache": 0.1164,
      "navigate": 0.508,
      "navigate_cache": 0.0013,
      "prerender": 0.0185,
      "reload": 0.0436,
      "restore": 0.0021,
      "soft_navigate": 0.2586
    },
    "form_factors": {
      "desktop": 0.2904,
      "phone": 0.6961,
      "tablet": 0.0134
    },
    "largest_contentful_paint_resource_type": {
      "image": 0.299,
      "text": 0.701
    },
    "navigation_types": {
      "back_forward": 0.0695,
      "back_forward_cache": 0.157,
      "navigate": 0.6853,
      "navigate_cache": 0.0017,
      "prerender": 0.025,
      "reload": 0.0587,
      "restore": 0.0028
    }
  },
  "metrics": [
    {
      "distribution": {
        "good": 0.9565,
        "needs_improvement": 0.0222,
        "poor": 0.0213
      },
      "good_max": 0.1,
      "id": "cls",
      "metric": "cumulative_layout_shift",
      "p75": 0,
      "poor_over": 0.25,
      "rating": "good",
      "unit": "score"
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
| `collection_period.first_date` | Start date of the 28-day rolling collection window in YYYY-MM-DD format. |
| `core_web_vitals.passes` | Boolean flag indicating whether the URL or origin passes the overall Core Web Vitals assessment. |
| `core_web_vitals.assessed[]` | Short code of each metric included in the overall pass evaluation, such as lcp, inp, or cls. |
| `fractions.form_factors.phone` | Decimal fraction between 0 and 1 representing the share of visits recorded on mobile phones. |
| `metrics[].metric` | Full identifier of the measured metric, such as cumulative_layout_shift or interaction_to_next_paint. |
| `metrics[].p75` | Value representing the 75th percentile of user experiences for the metric during the collection window. |
| `metrics[].unit` | Unit of measurement for the metric, such as ms for durations or score for unitless values. |
| `metrics[].rating` | Qualitative rating of the 75th percentile value, returning good, needs_improvement, or poor. |
| `metrics[].distribution.good` | Decimal fraction between 0 and 1 of real-user experiences that met the good threshold. |

### Notes

- You must specify either origin (scheme and host only, such as https://www.google.com) or url, but not both.
- Set formFactor to PHONE, DESKTOP, or TABLET to isolate specific device traffic, or omit it to aggregate all device types.
- To retrieve historical trends over multiple months rather than the latest 28-day snapshot, use [crux/history](history.md).
- Data comes from Chrome UX Report and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/crux/current.json`](../../../catalog/models/crux/current.json) · Store page: https://www.sandbase.ai/model/crux/current
