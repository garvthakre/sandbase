# California Courts Rules Index API: pricing, parameters and code examples

`courts-ca/rules-index` · data API · California Courts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/california-courts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=courts-ca%2Frules-index#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find rule numbers on a subject before calling rule, or to list a whole title.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=courts-ca%2Frules-index#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=courts-ca%2Frules-index#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "courts-ca/rules-index", "title": "one"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('courts-ca/rules-index', {'title': 'one'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("courts-ca/rules-index", {
  "title": "one"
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
	result, err := c.Run(ctx, "courts-ca/rules-index", sandbase.Params{
		"title": "one",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/courts-ca/rules-index` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `title` | string | yes | Title slug as used in the page path.  |

## Details

The California Courts Rules Index API returns the complete table of contents for a specified title of the California Rules of Court. It takes a single `title` slug parameter and outputs all rule numbers, headings, section paths, and URLs for that division. The entire title is returned in a single response.

### Use cases

- Look up rule numbers and slugs within a title before fetching full rule content.
- Render navigation menus or tables of contents for California legal reference tools.
- Audit rule structural paths across divisions, chapters, and articles.
- Check the effective date and total rule count for a specific practice area title.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/courts-ca/rules-index" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title": "one"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `title` | string | Yes | Title slug as used in the page path. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "current_as_of": "2025-07-01",
  "edition": "2026",
  "heading": "Title One. Rules Applicable to All Courts",
  "observed_at_ms": 1798473695283,
  "rule_count": 27,
  "rules": [
    {
      "heading": "Rule 1.1. The California Rules of Court",
      "path": [
        "Chapter 1. Preliminary Rules"
      ],
      "rule_number": "1.1",
      "slug": "rule1_1",
      "url": "https://courts.ca.gov/cms/rules/index/one/rule1_1"
    }
  ],
  "title": "one",
  "url": "https://courts.ca.gov/cms/rules/index/one"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `current_as_of` | The effective date for the title's rules, formatted as YYYY-MM-DD. |
| `edition` | The publication edition year of the court rules. |
| `heading` | The full heading name and scope description for the title. |
| `rule_count` | Total count of individual rules listed under this title. |
| `rules[].heading` | The official rule number and title string. |
| `rules[].path` | List of structural parent containers, such as chapters or divisions, in hierarchical order. |
| `rules[].rule_number` | The standard numerical rule identifier as a string. |
| `rules[].slug` | The URL-safe identifier for the rule. |
| `rules[].url` | The direct web URL to the rule page on the California Courts portal. |

### Notes

- Accepted values for `title` are numbers written as words (`one` through `ten`), `standards` for Standards of Judicial Administration, and `ethics` for Code of Judicial Ethics.
- Responses are not paginated; the full list of rules for the requested title is returned at once.
- Individual rule text corresponding to items in `rules[]` can be fetched using [courts-ca/rule](rule.md).
- Data comes from California Courts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/courts-ca/rules-index.json`](../../../catalog/models/courts-ca/rules-index.json) · Store page: https://www.sandbase.ai/model/courts-ca/rules-index
