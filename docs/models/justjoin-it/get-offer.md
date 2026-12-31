# Just Join IT Offer Details API: pricing, parameters and code examples

`justjoin-it/get-offer` · data API · Just Join IT · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/just-join-it.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=justjoin-it%2Fget-offer#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Full detail and live open status of one offer found through search_offers, company_offers or a justjoin.it link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=justjoin-it%2Fget-offer#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=justjoin-it%2Fget-offer#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "justjoin-it/get-offer", "slug": "link-group-python-data-engineer-warszawa-python"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('justjoin-it/get-offer', {'slug': 'link-group-python-data-engineer-warszawa-python'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("justjoin-it/get-offer", {
  "slug": "link-group-python-data-engineer-warszawa-python"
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
	result, err := c.Run(ctx, "justjoin-it/get-offer", sandbase.Params{
		"slug": "link-group-python-data-engineer-warszawa-python",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/justjoin-it/get-offer` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://justjoin.it/job-offer/<slug> URL instead of slug.  |
| `slug` | string |  | Offer slug, e.g. link-group-python-data-engineer-warszawa-python (from search_offers offers[].slug).  |

## Details

Returns complete details and the active listing status for a single job offer on Just Join IT. Requests require either the offer's unique slug or a direct justjoin.it/job-offer URL. If an offer slug was renamed on the platform, the endpoint resolves it to the active slug.

### Use cases

- Fetch the full HTML job description and application link for an offer discovered via [justjoin-it/search-offers](search-offers.md).
- Verify whether a specific job listing is still actively accepting applications before displaying it to candidates.
- Extract skill requirements, seniority levels, and expected proficiency tiers for tech recruitment analysis.
- Retrieve salary ranges across contract types like B2B or permanent contracts and multiple currencies.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/justjoin-it/get-offer" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "link-group-python-data-engineer-warszawa-python"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Offer slug, e.g. link-group-python-data-engineer-warszawa-python (from search_offers offers[].slug). |
| `url` | string | No | A pasted https://justjoin.it/job-offer/<slug> URL instead of slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "apply_url": "https://linkgroup.recruitify.ai/job/9eebc674-971d-4069-b11b-59b1b69550e0?sourceId=37",
  "banner_url": null,
  "category_key": "python",
  "category_parent_key": null,
  "company": {
    "logo_url": "https://public.justjoin.it/companies/logos/original/b8ec131a1074810a98be228aa03cc01502dd077b.jpg?1675962484",
    "name": "Link Group",
    "profile_cover_photo_url": "https://imgproxy.justjoinit.tech/IK10ILl-odAyEmryx6glRArhkuA6wxo5FImEGcqSOco/w:1280/q:90/f:webp/plain/https://s3.eu-west-1.amazonaws.com/public.justjoin.com/...",
    "profile_short_description_html": "<p>Hundreds of IT opportunities are waiting for you-let’s make it happen! Since 2016, our team of tech enthusiasts has been building exceptional IT teams for...",
    "profile_slug": "link-group",
    "profile_url": "https://justjoin.it/brands/story/link-group",
    "size": null,
    "website": null
  },
  "cover_image_url": "https://og-image.justjoin.it/ogimage/justjoinit/link-group-python-data-engineer-warszawa-python",
  "description_html": "<p>Python Engineer</p><p><strong>About the Role</strong></p><p>We are looking for an experienced Python Engineer to join a large-scale, technically demanding...",
  "employment_types": [
    {
      "currency": "PLN",
      "currency_source": "original",
      "from": null,
      "from_per_unit": null,
      "gross": false,
      "to": null,
      "to_per_unit": null,
      "type": "b2b",
      "unit": "month"
    }
  ],
  "experience_level": "mid",
  "expired_at": "2026-11-29T22:59:59.999Z",
  "hybrid_work_schedule": {
    "office_days": null,
    "remote_days": null
  },
  "id": "f4b397f8-8eb2-4c5e-ad1b-71a1f3a9e11b",
  "is_active": false,
  "is_open_to_hire_ukrainians": false,
  "languages": [],
  "location": {
    "city": "Warszawa",
    "country_code": "PL",
    "id": "9517ac2f-806a-4596-8089-9308261974c0",
    "latitude": 52.2296756,
    "longitude": 21.0122287,
    "street": "-"
  },
  "locations": [
    {
      "city": "Warszawa",
      "latitude": 52.2296756,
      "longitude": 21.0122287,
      "slug": "link-group-python-data-engineer-warszawa-python",
      "street": "-"
    }
  ],
  "nice_to_have_skills": [],
  "observed_at_ms": 1798442887146,
  "published_at": "2026-11-26T10:05:08.380682Z",
  "requested_slug": "link-group-python-data-engineer-warszawa-python",
  "required_skills": [
    {
      "level": 4,
      "name": "Python"
    }
  ],
  "slug": "link-group-python-data-engineer-warszawa-python",
  "source": "justjoin.it",
  "source_url": "https://justjoin.it/api/candidate-api/offers/link-group-python-data-engineer-warszawa-python",
  "title": "Python Data Engineer",
  "url": "https://justjoin.it/job-offer/link-group-python-data-engineer-warszawa-python",
  "video_url": null,
  "working_time": "full_time",
  "workplace_type": "hybrid"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `is_active` | Boolean flag indicating whether the job offer is currently live and open for applications. |
| `title` | The job position title. |
| `description_html` | Full text of the job description formatted as HTML. |
| `apply_url` | External URL where the candidate can submit their job application. |
| `employment_types[].type` | Contract type for the compensation model, such as 'b2b' or permanent employment. |
| `employment_types[].currency` | Three-letter ISO currency code for the associated salary range. |
| `experience_level` | Required seniority level for the role, such as 'mid' or 'senior'. |
| `workplace_type` | Work arrangement category, such as 'hybrid', 'remote', or 'office'. |
| `required_skills[].name` | Name of a mandatory skill or technology required for the position. |
| `required_skills[].level` | Numeric rating representing the expected proficiency level for the skill. |

### Notes

- You can query by either `slug` or a full `url` pointing to a `https://justjoin.it/job-offer/<slug>` page.
- Slugs that have been renamed by the platform automatically resolve to their new canonical slug, while invalid or nonexistent slugs return a not found response.
- Pair this endpoint with [justjoin-it/company-offers](company-offers.md) to inspect individual listings published by a specific employer.
- Data comes from Just Join IT and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/justjoin-it/get-offer.json`](../../../catalog/models/justjoin-it/get-offer.json) · Store page: https://www.sandbase.ai/model/justjoin-it/get-offer
