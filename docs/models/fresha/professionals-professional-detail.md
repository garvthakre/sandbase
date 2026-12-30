# Fresha Professionals Professional Detail API: pricing, parameters and code examples

`fresha/professionals-professional-detail` · data API · Fresha · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fresha.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fresha%2Fprofessionals-professional-detail#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Detail read after search_professionals or autocomplete, or for a pasted fresha.com/p/ link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fresha%2Fprofessionals-professional-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fresha%2Fprofessionals-professional-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fresha/professionals-professional-detail", "slug": "hannamari-schwartz-6531344"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fresha/professionals-professional-detail', {'slug': 'hannamari-schwartz-6531344'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fresha/professionals-professional-detail", {
  "slug": "hannamari-schwartz-6531344"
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
	result, err := c.Run(ctx, "fresha/professionals-professional-detail", sandbase.Params{
		"slug": "hannamari-schwartz-6531344",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fresha/professionals-professional-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://www.fresha.com/p/{slug} URL.  |
| `slug` | string |  | Professional slug as in https://www.fresha.com/p/{slug}. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |

## Details

This endpoint returns detailed profile data for a single professional on Fresha, including biographical details, languages, associated venue locations, service menus with pricing, and recent customer reviews. Requests require either the professional's profile slug or a full Fresha professional URL.

### Use cases

- Load complete profile details after finding a professional through [fresha/professionals-search-professionals](professionals-search-professionals.md).
- Parse and extract services, prices, and durations offered by a specific practitioner from a pasted profile link.
- Retrieve the physical venue addresses and contact numbers where an individual professional works.
- Display ratings, review counts, and recent feedback for a specific service provider.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fresha/professionals-professional-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "hannamari-schwartz-6531344"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Professional slug as in https://www.fresha.com/p/{slug}. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |
| `url` | string | No | A pasted https://www.fresha.com/p/{slug} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "about": "Hi! I am Hannamari. I have been working as a stylist since 1997. I absolutely love creating custom styles that bring out my clients best features. I often he...",
  "appointments_completed_formatted": "256",
  "avatar_url": "https://cdn-partners-api.fresha.com/user-account-avatars/processed/2229559/medium/c80d3f31-92f3-4f9d-ad22-f8abeca28a7f-6287.png",
  "book_now_employee_id": "5503648",
  "clients_served_formatted": "128",
  "display_name": "Hannamari Schwartz",
  "external_links": [
    {
      "kind": "INSTAGRAM",
      "url": "https://instagram.com/hannamari.schwartz"
    }
  ],
  "headline": "Master of haircuts, custom colors and special events styling.",
  "id": "6531344",
  "interests": [
    "Dogs"
  ],
  "is_verified": false,
  "languages": [
    "English"
  ],
  "locality": "Troutman Park, Fort Collins",
  "locations": [
    {
      "address": {
        "apartment_suite": null,
        "city": "Fort Collins",
        "country_code": "US",
        "formatted": "1015 West Horsetooth Road, 111, Troutman Park, Fort Collins, Colorado",
        "latitude": null,
        "longitude": null,
        "postal_code": "80526",
        "region": "Colorado",
        "street": "1015 West Horsetooth Road"
      },
      "business_type": "Beauty Salon",
      "contact_number": "+1 970-488-2733",
      "country_code": "US",
      "id": "3153608",
      "is_fresha_verified": true,
      "name": "Orchidee Salon and Spa",
      "owner_id": "3051035",
      "rating": 5,
      "rating_formatted": "5.0",
      "reviews_count": 184,
      "slug": "orchidee-salon-and-spa-fort-collins-1015-west-horsetooth-road-m37bb4qr",
      "url": "https://www.fresha.com/a/orchidee-salon-and-spa-fort-collins-1015-west-horsetooth-road-m37bb4qr"
    }
  ],
  "member_since": "2026-07-27",
  "observed_at_ms": 1798478250323,
  "price_note": "retail_price is the venue's advertised price; taxes and fees are not stated by the site.",
  "rating": 5,
  "rating_formatted": "5.0",
  "reviews": {
    "has_more": true,
    "latest": [
      {
        "author_name": "Nancy W",
        "context": "2 weeks ago  •  Custom Color and Cut",
        "date_formatted": "Fri, Dec 11, 2026 at 3:16 PM",
        "date_iso": null,
        "id": "01a2672d-8f9c-7210-807e-5c949fda5e44",
        "rating": 5,
        "reply": null,
        "text": "Hannahmari is a true professional, very skilled at both cutting hair and color techniques.  She takes her time,  listen’s closely, and applies her skills. \nW..."
      }
    ],
    "total": 36
  },
  "reviews_count": 36,
  "service_count": 38,
  "services": [
    {
      "description": "Revitalize your look with a stylish haircut designed just for you. Our skilled stylists will listen to your preferences and create a fresh, flattering style ...",
      "duration_caption": "1 hour",
      "id": "s:25000764",
      "includes": [],
      "kind": "service",
      "max_seconds": 3600,
      "min_seconds": null,
      "name": "Woman's Haircut",
      "non_discounted_price": null,
      "price_type": null,
      "retail_price": {
        "currency": "USD",
        "value": 75
      },
      "retail_price_formatted": "$75",
      "service_id": "25000764",
      "variants": [
        {
          "description": null,
          "duration_caption": "1 hour",
          "id": "28564050",
          "name": "Woman's Haircut",
          "retail_price_formatted": "$75"
        }
      ],
      "venue_slug": "orchidee-salon-and-spa-fort-collins-1015-west-horsetooth-road-m37bb4qr"
    }
  ],
  "slug": "hannamari-schwartz-6531344",
  "source": "www.fresha.com",
  "url": "https://www.fresha.com/p/hannamari-schwartz-6531344"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique identifier string assigned to the professional's profile. |
| `locations[].address.formatted` | The complete street address and locality of a venue where the professional operates. |
| `locations[].contact_number` | The telephone contact number for the associated venue. |
| `reviews.latest[].rating` | The numeric score awarded by the reviewer, on a scale up to 5. |
| `services[].name` | The title of the service provided by the professional. |
| `services[].max_seconds` | The maximum estimated duration of the service expressed in seconds. |
| `services[].retail_price.value` | The advertised price value for the service before applicable taxes and fees. |
| `services[].variants[].retail_price_formatted` | The localized display string representing the cost of a specific service variant. |

### Notes

- Provide either a valid `slug` matching `^[a-z0-9]+(-[a-z0-9]+)*$` or a full `https://www.fresha.com/p/{slug}` string in the `url` parameter.
- If the provided slug or URL does not correspond to an existing profile, the API returns a `not_found` error status.
- The `reviews.latest` array returns recent reviews, and `reviews.has_more` indicates whether additional reviews exist beyond the initial response.
- Data comes from Fresha and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fresha/professionals-professional-detail.json`](../../../catalog/models/fresha/professionals-professional-detail.json) · Store page: https://www.sandbase.ai/model/fresha/professionals-professional-detail
