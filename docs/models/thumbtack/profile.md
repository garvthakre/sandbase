# Thumbtack Pro Profile Details API: pricing, parameters and code examples

`thumbtack/profile` · data API · Thumbtack · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/thumbtack.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=thumbtack%2Fprofile#inspect)

**Price:** $0.01 per call · **Modes:** sync

Retrieve comprehensive professional profiles from Thumbtack using a service ID, category ID, and ZIP code. Returns business overviews, staff counts, offered services, and experience details.

## Pricing

- **$0.01 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=thumbtack%2Fprofile#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=thumbtack%2Fprofile#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "thumbtack/profile", "service_id": "599277696333332487", "category_id": "219264413294461288", "zip_code": "10001"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('thumbtack/profile', {'service_id': '599277696333332487', 'category_id': '219264413294461288', 'zip_code': '10001'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("thumbtack/profile", {
  "service_id": "599277696333332487",
  "category_id": "219264413294461288",
  "zip_code": "10001"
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
	result, err := c.Run(ctx, "thumbtack/profile", sandbase.Params{
		"service_id": "599277696333332487",
		"category_id": "219264413294461288",
		"zip_code": "10001",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/thumbtack/profile` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip_code` | string | yes | Parameter defines the US ZIP Code where the project is (e.g., 10001).  |
| `service_id` | string | yes | Parameter defines the Thumbtack ID of the pro's service. It's the number at the end of the profile URL: in https://www.thumbtack.com/ny/new-york/electrical-repairs/magnetic-electric/service/433261079401029632, the…  |
| `category_id` | string | yes | Parameter defines the Thumbtack ID of the service to show the profile for, like the service selected on Thumbtack's profile pages (e.g., 135471073929404729 for Lighting Installation). Thumbtack Search API results have…  |

## Details

Fetch detailed profile data for service providers listed on Thumbtack. The API requires a service ID, category ID, and a project ZIP code to return localized business metrics. Output includes business summaries, team sizes, and specific service categories offered.

### Use cases

- Verify contractor credentials and staff size before initiating contact.
- Catalog offered service subcategories and cleaning options for competitive analysis.
- Extract business background summaries and years in operation for vendor evaluation.
- Aggregate service provider metadata across localized US ZIP codes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/thumbtack/profile" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"service_id": "599277696333332487", "category_id": "219264413294461288", "zip_code": "10001"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `service_id` | string | Yes | Parameter defines the Thumbtack ID of the pro's service. It's the number at the end of the profile URL: in https://www.thumbtack.com/ny/new-york/electrical-repairs/magnetic-electric/service/433261079401029632, the service ID is 433261079401029632. Thumbtack Search API results have it in service_id. |
| `category_id` | string | Yes | Parameter defines the Thumbtack ID of the service to show the profile for, like the service selected on Thumbtack's profile pages (e.g., 135471073929404729 for Lighting Installation). Thumbtack Search API results have it in category_id, and profile URLs opened from Thumbtack's search results in their category_pk parameter. |
| `zip_code` | string | Yes | Parameter defines the US ZIP Code where the project is (e.g., 10001). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "profile_results": {
    "employees": 3,
    "introduction": "I have 20 years of experience in cleaning, siding, roofing, windows, and chimneys.",
    "link": "https://www.thumbtack.com/ny/nanuet/house-cleaning/yupas-contractors/service/599277696333332487",
    "overview": [
      "Serves New York, NY"
    ],
    "payment_methods": "Ask this pro about their preferred payment method.",
    "service_id": "599277696333332487",
    "services_offered": [
      {
        "offered": [
          "Standard cleaning"
        ],
        "title": "Cleaning type"
      }
    ],
    "thumbnail": "https://production-next-images-cdn.thumbtack.com/i/599278608143646723/desktop/standard/400square-legacy",
    "title": "Yupa’s contractors",
    "years_in_business": 9
  },
  "search_metadata": {
    "created_at": "2026-12-28 03:55:08 UTC",
    "id": "6b31dd9c6b036f7e100234ee",
    "json_endpoint": "https://serpapi.com/searches/hZQXeMcJ9ItKRH1bPxtXjrcw5azIUYoV3P_eDWsPBUc/6b31dd9c6b036f7e100234ee.json",
    "markdown_endpoint": "https://serpapi.com/searches/hZQXeMcJ9ItKRH1bPxtXjrcw5azIUYoV3P_eDWsPBUc/6b31dd9c6b036f7e100234ee.md",
    "prettify_html_file": "https://serpapi.com/searches/hZQXeMcJ9ItKRH1bPxtXjrcw5azIUYoV3P_eDWsPBUc/6b31dd9c6b036f7e100234ee.prettify",
    "processed_at": "2026-12-28 03:55:08 UTC",
    "raw_html_file": "https://serpapi.com/searches/hZQXeMcJ9ItKRH1bPxtXjrcw5azIUYoV3P_eDWsPBUc/6b31dd9c6b036f7e100234ee.html",
    "status": "Success",
    "thumbtack_profile_url": "https://www.thumbtack.com/ny/nanuet/house-cleaning/yupas-contractors/service/599277696333332487?category_pk=219264413294461288&zip_code=10001",
    "total_time_taken": 0.71
  },
  "search_parameters": {
    "category_id": "219264413294461288",
    "engine": "thumbtack_profile",
    "service_id": "599277696333332487",
    "zip_code": "10001"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `profile_results.title` | The business or professional name displayed on the profile. |
| `profile_results.employees` | The total number of staff members reported by the business. |
| `profile_results.years_in_business` | The number of operational years reported by the contractor. |
| `profile_results.introduction` | The bio or introductory statement provided by the contractor. |
| `profile_results.overview[]` | High-level summary points covering service area, team size, and operating tenure. |
| `profile_results.services_offered[].title` | The grouping category for specific tasks the provider performs. |
| `profile_results.services_offered[].offered[]` | Specific individual services provided under a service grouping. |
| `profile_results.link` | The canonical URL to the Thumbtack service profile page. |

### Notes

- The service_id corresponds to the numeric identifier at the end of a Thumbtack profile URL.
- The zip_code parameter accepts standard 5-digit US ZIP codes to localize service availability.
- The category_id corresponds to the numeric service classification ID found in profile URLs or search results.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/thumbtack/profile.json`](../../../catalog/models/thumbtack/profile.json) · Store page: https://www.sandbase.ai/model/thumbtack/profile
