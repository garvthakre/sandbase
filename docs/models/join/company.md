# JOIN job ads Company API: pricing, parameters and code examples

`join/company` · data API · JOIN job ads · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/join-job-ads.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=join%2Fcompany#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To resolve an employer slug (the segment after join.com/companies/) to its numeric company id and city ids before listing jobs, or to read the employer's benefits and offices.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=join%2Fcompany#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=join%2Fcompany#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "join/company", "company_slug": "accenture"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('join/company', {'company_slug': 'accenture'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("join/company", {
  "company_slug": "accenture"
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
	result, err := c.Run(ctx, "join/company", sandbase.Params{
		"company_slug": "accenture",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/join/company` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted employer page URL https://join.com/companies/<slug>. Exactly one of company_slug or url. Pattern: ^https?://.  |
| `company_slug` | string |  | The employer's slug on join.com: the segment after https://join.com/companies/ (equals company.domain in JOIN payloads), e.g. accenture, join. Case-insensitive. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$.  |

## Details

The JOIN job ads Company API retrieves public profile details for an employer listed on join.com. It requires either a company slug or the employer's profile page URL. The returned payload includes company identifiers, HQ location, employee size range, benefits, core values, and office locations with active job counts.

### Use cases

- Resolve an employer slug into its numeric company_id and office city IDs before querying jobs.
- Extract workplace benefits and corporate values to display on job aggregator profile pages.
- Map an employer's physical office footprint and track the distribution of active job openings per location.
- Enrich company database records with verified headquarters coordinates, industry metadata, and official social media links.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/join/company" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company_slug": "accenture"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company_slug` | string | No | The employer's slug on join.com: the segment after https://join.com/companies/ (equals company.domain in JOIN payloads), e.g. accenture, join. Case-insensitive. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$. |
| `url` | string | No | A pasted employer page URL https://join.com/companies/<slug>. Exactly one of company_slug or url. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "benefits": [
    {
      "description": "Funded training, courses and certifications to grow your skills.",
      "id": 6,
      "name": "Career training",
      "type": "DEVELOPMENT"
    }
  ],
  "company_id": 1067,
  "company_slug": "accenture",
  "description": "Accenture is a business reinvention and technology company. Our ambition is to be the reinvention partner of choice for our clients and lead in the safe, wid...",
  "id_param": "1067-accenture",
  "industry": {
    "id": 402,
    "name": "Strategic Management Services",
    "slug": "strategic_management_services"
  },
  "is_public": true,
  "lat": 47.37689971923828,
  "linkedin_url": "https://www.linkedin.com/company/accenture-dach",
  "lng": 8.5416898727417,
  "location": "Zürich, Switzerland",
  "logo_id": "5b741e1ed6ed89002375215b",
  "name": "Accenture",
  "number_of_employees": "5001+",
  "observed_at_ms": 1798442043859,
  "offices": [
    {
      "city_id": "d2dbd866-b642-4378-ae00-33a6b3e48f4f",
      "city_name": "Frankfurt am Main",
      "country_id": 86,
      "country_name": "Germany",
      "id": 111836,
      "is_default": true,
      "name": null,
      "online_jobs_count": 5,
      "postal_code": null,
      "street_name": null,
      "street_number": null
    }
  ],
  "social_media_links": [
    {
      "platform": "INSTAGRAM",
      "url": "https://www.instagram.com/accenturedach/"
    }
  ],
  "source": "join.com",
  "source_url": "https://join.com/api/companies/by-domain/accenture?locale=en-us",
  "spontaneous_application_enabled": true,
  "url": "https://join.com/companies/accenture",
  "values": [
    {
      "id": 8,
      "name": "Community"
    }
  ],
  "website": "https://www.accenture.com/de-en/careers"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `company_id` | The unique numeric identifier assigned to the employer by JOIN. |
| `company_slug` | The company's URL handle used on join.com/companies/. |
| `number_of_employees` | The company size category represented as a range string, such as '5001+'. |
| `industry.name` | The standard name of the business sector the company operates in. |
| `benefits[].name` | The short title of an employee perk or benefit offered by the company. |
| `offices[].city_id` | The UUID of the city where this office is located, usable as a filter in job searches. |
| `offices[].online_jobs_count` | The integer count of currently active job postings associated with this office location. |
| `social_media_links[].url` | The web address for an official company profile on an external social network. |
| `spontaneous_application_enabled` | Boolean flag indicating whether the employer accepts open-ended or unsolicited applications. |

### Notes

- Provide exactly one lookup parameter: either `company_slug` (e.g., 'accenture') or the full profile `url`.
- Use the returned `company_id` and office `city_id` values to query targeted open positions via [join/jobs](jobs.md).
- Office street names and postal codes may return null if the employer has not configured full address details.
- Data comes from JOIN job ads and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/join/company.json`](../../../catalog/models/join/company.json) · Store page: https://www.sandbase.ai/model/join/company
