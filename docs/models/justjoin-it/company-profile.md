# Just Join IT Company Profile API: pricing, parameters and code examples

`justjoin-it/company-profile` · data API · Just Join IT · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/just-join-it.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=justjoin-it%2Fcompany-profile#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Employer background for a company found through search_offers (company_profile_slug), companies or get_offer.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=justjoin-it%2Fcompany-profile#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=justjoin-it%2Fcompany-profile#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "justjoin-it/company-profile", "company_slug": "link-group"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('justjoin-it/company-profile', {'company_slug': 'link-group'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("justjoin-it/company-profile", {
  "company_slug": "link-group"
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
	result, err := c.Run(ctx, "justjoin-it/company-profile", sandbase.Params{
		"company_slug": "link-group",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/justjoin-it/company-profile` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://justjoin.it/brands/story/<slug> URL instead of company_slug.  |
| `company_slug` | string |  | Company profile slug, e.g. link-group.  |

## Details

This API retrieves the published employer brand profile for a specific company on Just Join IT. It accepts either a company slug or a direct brand profile URL as input. The response provides structured corporate metadata, benefits, work policies, and formatted profile text sections.

### Use cases

- Enrich job postings retrieved via other endpoints with company background, perks, and working conditions.
- Verify employer attributes such as headcount, founding year, headquarters origin, and legal contract types.
- Extract structured employee benefits and workplace policies like dress codes and working hours for company research.
- Collect company social media profile links and promotional story content for employer directory pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/justjoin-it/company-profile" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company_slug": "link-group"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company_slug` | string | No | Company profile slug, e.g. link-group. |
| `url` | string | No | A pasted https://justjoin.it/brands/story/<slug> URL instead of company_slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "benefits": [
    {
      "icon_url": "https://s3.eu-west-1.amazonaws.com/public.justjoin.com/company_profiles/icons/benefits/flexible_hours.png",
      "key": "flexible_hours",
      "title": "Flexible Working Hours"
    }
  ],
  "company_type": "agency",
  "departments": [
    {
      "name": "Human Resources & IT Outsourcing"
    }
  ],
  "description_html": "<p>Hundreds of IT opportunities are waiting for you-let’s make it happen! Since 2016, our team of tech enthusiasts has been building exceptional IT teams for...",
  "dress_codes": [
    "none"
  ],
  "employees_count": "501",
  "employment_types": [
    "b2b"
  ],
  "id": "90ccb9b0-37c6-46b5-b446-d63ab0ab8740",
  "industry": "it_software",
  "language": "English",
  "logo_url": "https://public.justjoin.it/companies/logos/original/b8ec131a1074810a98be228aa03cc01502dd077b.jpg?1675962484",
  "name": "Link Group",
  "observed_at_ms": 1798442885729,
  "origin": "Poland",
  "section_types": [
    "Overview"
  ],
  "slug": "link-group",
  "social_links": [
    {
      "type": "Facebook",
      "url": "https://facebook.com/Link.Group.Polska"
    }
  ],
  "source": "justjoin.it",
  "source_url": "https://justjoin.it/api/candidate-api/company-profiles/by-slug/link-group/published",
  "text_blocks": [
    {
      "content_html": "<p>We're a team of highly dedicated and passionate individuals who truly believe in making an impact and producing incredible results on a large scale.<br />...",
      "section": "AboutUs",
      "tagline": "About Link Group",
      "title_html": "<p>Who are we?</p>"
    }
  ],
  "tier": "Expert",
  "url": "https://justjoin.it/brands/story/link-group",
  "work_modes": [
    "partly_remote"
  ],
  "working_hours": {
    "from": "9:00",
    "to": "17:00"
  },
  "year_of_foundation": "2016"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The official display name of the employer. |
| `slug` | The URL slug identifier for the company on the platform. |
| `employees_count` | The reported number of employees as a numeric string or lower bracket bound. |
| `benefits[].title` | The human-readable label for a specific employee benefit or workplace perk. |
| `work_modes[]` | Permitted working arrangements, such as remote or hybrid. |
| `working_hours` | Standard business hours containing 'from' and 'to' time strings in 24-hour format. |
| `social_links[].url` | The external destination URL for the company's social media page. |
| `text_blocks[].content_html` | HTML-formatted narrative text describing a specific section of the company's brand story. |

### Notes

- You must provide either `company_slug` or a complete brand story `url` pointing to `https://justjoin.it/brands/story/<slug>`.
- You can retrieve valid company slugs using [justjoin-it/companies](companies.md) or from the `company_profile_slug` field returned by [justjoin-it/search-offers](search-offers.md).
- HTML fields like `description_html` and `text_blocks[].content_html` contain escaped HTML tags for rich text presentation.
- Data comes from Just Join IT and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/justjoin-it/company-profile.json`](../../../catalog/models/justjoin-it/company-profile.json) · Store page: https://www.sandbase.ai/model/justjoin-it/company-profile
