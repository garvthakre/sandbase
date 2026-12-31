# Printables Maker Profile API: pricing, parameters and code examples

`printables/get-maker` · data API · Printables · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/printables.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=printables%2Fget-maker#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When a model card or detail gives a maker id and you need the maker's identity or reach.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=printables%2Fget-maker#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=printables%2Fget-maker#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "printables/get-maker", "user_id": "62112"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('printables/get-maker', {'user_id': '62112'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("printables/get-maker", {
  "user_id": "62112"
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
	result, err := c.Run(ctx, "printables/get-maker", sandbase.Params{
		"user_id": "62112",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/printables/get-maker` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `user_id` | string | yes | Numeric user id, e.g. 62112 (maker.id on a model). Pattern: ^[0-9]{1,12}$.  |

## Details

This API retrieves the public profile details of a Printables maker. It returns identity information, bio, verification status, and aggregate statistics such as total downloads, makes, and follower counts. A single numeric user ID is required in the request.

### Use cases

- Displaying author attribution and profile badges next to 3D model listings.
- Evaluating creator reach and engagement using total download and follower counts.
- Validating whether an account represents a verified designer or corporate brand.
- Constructing links to external creator portfolios using the profile handle and URL.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/printables/get-maker" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "62112"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `user_id` | string | Yes | Numeric user id, e.g. 62112 (maker.id on a model). Pattern: ^[0-9]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "maker": {
    "avatar_url": "https://media.printables.com/media/auth/avatars/7f/7f879268-c43b-47cb-b763-8a73206f9d3a.jpg",
    "bio": "Fusion 360, Prusa MINI",
    "can_be_followed": true,
    "company": false,
    "date_created": "2020-04-11T22:47:22.136876+00:00",
    "download_count": 4319,
    "followers_count": 1,
    "following_count": 3,
    "handle": "majkjanu_62112",
    "id": "62112",
    "makes_count": 2,
    "profile_level": 10,
    "url": "https://www.printables.com/@majkjanu_62112",
    "username": "majkjanu",
    "verified": false
  },
  "observed_at_ms": 1798477200559
}
```

### Response fields

| Field | Meaning |
|---|---|
| `maker.id` | The unique numeric identifier for the maker, formatted as a string. |
| `maker.handle` | The unique profile slug used in the maker's public Printables URL. |
| `maker.date_created` | The account creation timestamp in ISO 8601 format with UTC offset. |
| `maker.download_count` | Total lifetime model downloads across all designs published by the maker. |
| `maker.makes_count` | Total count of community print photos (makes) shared by this user. |
| `maker.profile_level` | The maker's current account level on the platform represented as an integer. |
| `maker.verified` | Boolean flag indicating whether the account holds verified status. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the profile data was recorded. |

### Notes

- The `user_id` parameter must be a numeric string matching the regular expression `^[0-9]{1,12}$`.
- To retrieve the models published by this user, pass the maker's ID into [printables/list-models](list-models.md).
- You can extract maker IDs from model metadata returned by [printables/get-model](get-model.md).
- Data comes from Printables and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/printables/get-maker.json`](../../../catalog/models/printables/get-maker.json) · Store page: https://www.sandbase.ai/model/printables/get-maker
