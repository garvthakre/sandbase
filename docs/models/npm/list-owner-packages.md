# npm Maintainer Packages API: pricing, parameters and code examples

`npm/list-owner-packages` · data API · npm · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/npm.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=npm%2Flist-owner-packages#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List everything a maintainer or an organization posts; provide exactly one of `user` or `org`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=npm%2Flist-owner-packages#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=npm%2Flist-owner-packages#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "npm/list-owner-packages", "org": "expressjs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('npm/list-owner-packages', {'org': 'expressjs'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("npm/list-owner-packages", {
  "org": "expressjs"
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
	result, err := c.Run(ctx, "npm/list-owner-packages", sandbase.Params{
		"org": "expressjs",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/npm/list-owner-packages` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `org` | string |  | npm organization (scope without `@`), as in `https://www.npmjs.com/org/{org}`. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]*$.  |
| `page` | number |  | 0-based page of 25 packages.  |
| `user` | string |  | npm username, as in `https://www.npmjs.com/~{user}`. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]*$.  |

## Details

Returns profile details and a paginated list of npm packages maintained by a specific user or owned by an organization. The response includes package release metadata, distribution tags, maintainer lists, and high-impact flags. Requests require either an org or user parameter, with an optional 0-based page number.

### Use cases

- Auditing all published packages associated with a corporate npm organization.
- Cataloging open-source packages maintained by an individual developer.
- Identifying high-impact packages within an organization's repository portfolio.
- Tracking TypeScript type package availability across an author's packages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/npm/list-owner-packages" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"org": "expressjs"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `org` | string | No | npm organization (scope without `@`), as in `https://www.npmjs.com/org/{org}`. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]*$. |
| `page` | number | No | 0-based page of 25 packages. |
| `user` | string | No | npm username, as in `https://www.npmjs.com/~{user}`. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1797263151809,
  "owner": {
    "created": "2015-04-26T05:52:19.041Z",
    "description": null,
    "full_name": null,
    "github": "expressjs",
    "name": "expressjs",
    "type": "org"
  },
  "packages": [
    {
      "created": "2015-02-26T10:59:55.549Z",
      "description": "Higher-level content negotiation",
      "dist_tags": [
        {
          "tag": "latest",
          "version": "1.3.9"
        }
      ],
      "is_high_impact": true,
      "maintainers": [
        "ulisesgascon"
      ],
      "name": "accepts",
      "package_url": "https://www.npmjs.com/package/accepts",
      "published_at": "2026-12-07T18:47:10.070Z",
      "publisher": "blakeembrey",
      "types_package": "@types/accepts",
      "updated": "2025-09-15T18:35:57.825Z",
      "version": "1.3.9"
    }
  ],
  "page": 0,
  "per_page": 25,
  "source_url": "https://www.npmjs.com/org/expressjs",
  "total": 72
}
```

### Response fields

| Field | Meaning |
|---|---|
| `owner.name` | The npm username or organization identifier. |
| `owner.type` | Account type for the owner, such as "org". |
| `total` | Total number of packages published or maintained by the owner. |
| `packages[].name` | Package name as published on the npm registry. |
| `packages[].version` | Current latest semantic version string for the package. |
| `packages[].dist_tags[].tag` | Distribution tag label, such as "latest" or "next". |
| `packages[].is_high_impact` | Boolean flag indicating whether npm considers the package high-impact based on popularity. |
| `packages[].maintainers[]` | npm username of an account with publish rights to the package. |
| `packages[].published_at` | ISO 8601 timestamp of when the listed version was published. |

### Notes

- Requests must supply exactly one of "org" or "user"; providing both or neither will fail.
- Pagination is 0-based using the "page" parameter and returns up to 25 packages per page.
- To retrieve full dependency details or historical version manifests for a discovered package, use [npm/get-package](get-package.md).
- Data comes from npm and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/npm/list-owner-packages.json`](../../../catalog/models/npm/list-owner-packages.json) · Store page: https://www.sandbase.ai/model/npm/list-owner-packages
