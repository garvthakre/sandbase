# NuGet Autocomplete Packages API: pricing, parameters and code examples

`nuget/autocomplete-packages` · data API · NuGet · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nuget.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nuget%2Fautocomplete-packages#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a partial NuGet package name prefix into matching package IDs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nuget%2Fautocomplete-packages#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nuget%2Fautocomplete-packages#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nuget/autocomplete-packages", "prefix": "Newtonsoft"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nuget/autocomplete-packages', {'prefix': 'Newtonsoft'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nuget/autocomplete-packages", {
  "prefix": "Newtonsoft"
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
	result, err := c.Run(ctx, "nuget/autocomplete-packages", sandbase.Params{
		"prefix": "Newtonsoft",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nuget/autocomplete-packages` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `take` | number |  | Maximum package IDs to return (1 to 100, default 20).  |
| `prefix` | string | yes | Package ID prefix to autocomplete.  |
| `prerelease` | boolean |  | Include packages that only have prerelease versions. Defaults to false.  |

## Details

The NuGet Autocomplete Packages API returns a list of package identifiers matching a specified query prefix alongside the total count of matches. It requires a prefix string and accepts optional parameters to control result limits and include prerelease packages.

### Use cases

- Providing interactive package name autocompletion within developer IDEs and command-line interfaces.
- Checking whether a desired package name prefix is already in use before publishing a new package.
- Powering search suggestion dropdowns in internal package management dashboards.
- Discovering related packages within a shared namespace prefix like Microsoft or Newtonsoft.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nuget/autocomplete-packages" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prefix": "Newtonsoft"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `prefix` | string | Yes | Package ID prefix to autocomplete. |
| `prerelease` | boolean | No | Include packages that only have prerelease versions. Defaults to false. |
| `take` | number | No | Maximum package IDs to return (1 to 100, default 20). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "package_ids": [
    "Newtonsoft.Json"
  ],
  "prefix": "Newtonsoft",
  "total_hits": 610
}
```

### Response fields

| Field | Meaning |
|---|---|
| `package_ids` | Array of package identifier strings matching the requested prefix. |
| `package_ids[]` | A specific NuGet package identifier matching the prefix query. |
| `prefix` | The input prefix string used to generate the autocomplete suggestions. |
| `total_hits` | Total number of matching package identifiers found across the registry. |

### Notes

- The `take` parameter accepts an integer between 1 and 100 to limit the number of returned identifiers, defaulting to 20.
- Set `prerelease` to true to include packages that only have prerelease versions available.
- This endpoint returns only identifier strings; use [nuget/get-package](get-package.md) or [nuget/search-packages](search-packages.md) to retrieve full metadata and descriptions.
- Data comes from NuGet and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nuget/autocomplete-packages.json`](../../../catalog/models/nuget/autocomplete-packages.json) · Store page: https://www.sandbase.ai/model/nuget/autocomplete-packages
