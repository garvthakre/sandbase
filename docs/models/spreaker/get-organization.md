# Spreaker Organization Details API: pricing, parameters and code examples

`spreaker/get-organization` · data API · Spreaker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/spreaker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=spreaker%2Fget-organization#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have an organization_id or a spreaker.com/organization/ URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=spreaker%2Fget-organization#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=spreaker%2Fget-organization#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "spreaker/get-organization", "organization_id": 12928053}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('spreaker/get-organization', {'organization_id': 12928053})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("spreaker/get-organization", {
  "organization_id": 12928053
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
	result, err := c.Run(ctx, "spreaker/get-organization", sandbase.Params{
		"organization_id": 12928053,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/spreaker/get-organization` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A www.spreaker.com/organization/{slug}--{organization_id} URL (the id after the final `--` is used).  |
| `organization_id` | number |  | Spreaker organization id.  |

## Details

This API retrieves public profile metadata for a Spreaker podcast organization. It returns the organization's name, identifiers, web URLs, and profile image links. Requests require either a numeric organization ID or a canonical Spreaker organization profile URL.

### Use cases

- Displaying publisher or network branding alongside a podcast listing.
- Resolving a Spreaker organization URL into a persistent numeric organization ID.
- Fetching full-resolution network profile artwork for directory displays.
- Validating organization identity before querying catalog endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/spreaker/get-organization" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"organization_id": 12928053}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `organization_id` | number | No | Spreaker organization id. |
| `url` | string | No | A www.spreaker.com/organization/{slug}--{organization_id} URL (the id after the final `--` is used). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "image_original_url": "https://d3wo5wojvuv7l.cloudfront.net/images.spreaker.com/original/0962409f9bff2f3637125b72c6e866fc.jpg",
  "image_url": "https://d3wo5wojvuv7l.cloudfront.net/t_square_limited_160/images.spreaker.com/original/0962409f9bff2f3637125b72c6e866fc.jpg",
  "name": "iHeart Podcasts",
  "observed_at_ms": 1798478139475,
  "organization_id": 12928053,
  "site_url": "https://www.spreaker.com/organization/iheart-podcasts--12928053",
  "slug": "iheart-podcasts"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `organization_id` | The unique numeric identifier for the Spreaker organization. |
| `name` | The public display name of the organization. |
| `slug` | The URL-friendly slug derived from the organization name. |
| `site_url` | The canonical web URL for the organization's public page on Spreaker. |
| `image_url` | URL pointing to a cropped 160x160 square version of the organization's profile image. |
| `image_original_url` | URL pointing to the uncropped original resolution profile image. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the profile record was captured. |

### Notes

- You can query using either the `organization_id` integer or a profile `url` containing `{slug}--{organization_id}`.
- When providing a `url`, the endpoint extracts the numeric identifier following the trailing `--` delimiter.
- To view podcasts published by the organization, pass the returned `organization_id` to [spreaker/list-organization-shows](list-organization-shows.md).
- Data comes from Spreaker and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/spreaker/get-organization.json`](../../../catalog/models/spreaker/get-organization.json) · Store page: https://www.sandbase.ai/model/spreaker/get-organization
