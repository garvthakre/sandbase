# Freelancer.com open projects Get Project API: pricing, parameters and code examples

`freelancer/get-project` · data API · Freelancer.com open projects · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/freelancer-com-open-projects.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=freelancer%2Fget-project#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_projects returned a project, or when the user pastes a freelancer.com/projects/ URL, to read the full brief, when it was posted, where the buyer is and whether bidding is still open.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=freelancer%2Fget-project#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=freelancer%2Fget-project#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "freelancer/get-project", "url": "https://www.freelancer.com/projects/javascript-website-design/website-overhaul-for-skincare-website"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('freelancer/get-project', {'url': 'https://www.freelancer.com/projects/javascript-website-design/website-overhaul-for-skincare-website'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("freelancer/get-project", {
  "url": "https://www.freelancer.com/projects/javascript-website-design/website-overhaul-for-skincare-website"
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
	result, err := c.Run(ctx, "freelancer/get-project", sandbase.Params{
		"url": "https://www.freelancer.com/projects/javascript-website-design/website-overhaul-for-skincare-website",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/freelancer/get-project` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number |  | Project number from search_projects. Prefer url: Freelancer does not resolve every project number.  |
| `url` | string |  | The project page URL, such as the url of a search_projects row. Preferred over id. Pattern: ^https?://(www\.)?freelancer\.com/projects/.+$.  |

## Details

This endpoint returns detailed data for a single Freelancer.com project, including its full brief, bidding status, budget, buyer profile, and required skills. It requires either a project page URL or a numeric project ID, with the URL preferred for reliable resolution.

### Use cases

- Retrieving the full project description and skill requirements after finding a listing in search results.
- Checking whether a project is currently active and accepting new bids before preparing a proposal.
- Evaluating client credibility by inspecting their country, verification flags, and account age.
- Analyzing project budgets and average bid amounts to estimate market rates for specific skills.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/freelancer/get-project" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.freelancer.com/projects/javascript-website-design/website-overhaul-for-skincare-website"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | No | Project number from search_projects. Prefer url: Freelancer does not resolve every project number. |
| `url` | string | No | The project page URL, such as the url of a search_projects row. Preferred over id. Pattern: ^https?://(www\.)?freelancer\.com/projects/.+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "average_bid": 309,
  "bid_count": 25,
  "budget": {
    "currency": "USD",
    "formatted": "$100-500 USD",
    "max": 500,
    "min": 100,
    "per": "project",
    "usd_rate": 1
  },
  "category": "JavaScript",
  "client": {
    "country": "United States",
    "country_code": "US",
    "deposit_made": true,
    "email_verified": true,
    "member_since": "2004-12-24T22:53:33Z",
    "payment_verified": false,
    "phone_verified": false,
    "rating": 0,
    "review_count": 0
  },
  "description": "We are getting ready to launch a new website to spin-off our skincare products into their own site.  A very crude start is at [login to view URL]\r\n\r\nThis pro...",
  "ends_at": "2005-02-17T02:40:38Z",
  "how_to_reply": {
    "method": "bid",
    "note": "Bids are placed on the project page by a signed-in Freelancer.com account; the buyer reads bids and messages there. Freelancer.com shows no buyer contact det...",
    "url": "https://www.freelancer.com/projects/javascript-website-design/website-overhaul-for-skincare-website"
  },
  "id": 12345,
  "local": false,
  "observed_at_ms": 1798442034243,
  "open_for_bids": false,
  "posted_at": "2005-02-10T02:40:38Z",
  "skills": [
    {
      "id": 9,
      "name": "JavaScript",
      "slug": "javascript"
    }
  ],
  "source": "Freelancer.com public job search and project pages",
  "status": "closed",
  "sub_status": "cancel_buyer",
  "title": "Website overhaul for skincare website",
  "type": "fixed",
  "url": "https://www.freelancer.com/projects/javascript-website-design/website-overhaul-for-skincare-website"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The headline title of the project. |
| `description` | The complete project brief and specification written by the client. |
| `open_for_bids` | Boolean flag indicating whether the project is actively accepting proposals. |
| `budget.currency` | Three-letter currency code for the client's listed budget. |
| `budget.min` | Minimum budget amount specified by the client in their local currency. |
| `budget.usd_rate` | Conversion rate from the client's project currency to US Dollars. |
| `average_bid` | Average value of all proposals currently submitted for this project. |
| `client.country` | Country where the client's account is registered. |
| `client.member_since` | ISO 8601 UTC timestamp of when the client registered their account. |
| `skills[].name` | Display name of a required skill or category tag associated with the project. |

### Notes

- Supply `url` instead of `id` when possible, as Freelancer does not resolve every project number and may return not found for valid projects.
- When providing `url`, the input must match the pattern `^https?://(www\.)?freelancer\.com/projects/.+$`.
- You can source valid project URLs and IDs using [freelancer/search-projects](search-projects.md).
- Data comes from Freelancer.com open projects and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/freelancer/get-project.json`](../../../catalog/models/freelancer/get-project.json) · Store page: https://www.sandbase.ai/model/freelancer/get-project
