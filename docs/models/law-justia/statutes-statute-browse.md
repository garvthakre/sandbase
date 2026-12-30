# Justia Law Statutes Statute Browse API: pricing, parameters and code examples

`law-justia/statutes-statute-browse` · data API · Justia Law · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/justia-law.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=law-justia%2Fstatutes-statute-browse#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List one level of a state's statutory code on Justia: the codes/titles of the newest edition when `path` is omitted, otherwise the parts, chapters, articles or sections under that Justia codes path.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=law-justia%2Fstatutes-statute-browse#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=law-justia%2Fstatutes-statute-browse#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "law-justia/statutes-statute-browse", "state": "california"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('law-justia/statutes-statute-browse', {'state': 'california'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("law-justia/statutes-statute-browse", {
  "state": "california"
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
	result, err := c.Run(ctx, "law-justia/statutes-statute-browse", sandbase.Params{
		"state": "california",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/law-justia/statutes-statute-browse` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A law.justia.com/codes/ listing URL, e.g. https://law.justia.com/codes/mississippi/title-57/chapter-75/. Mutually exclusive with state/path. Pattern: ^https?://(www\.)?law\.justia\.com/codes/[A-Za-z0-9._/-]+$.  |
| `path` | string |  | Justia codes path below /codes/, with or without the state prefix, e.g. code-pen or california/code-pen/part-1. Omit to list the state's codes. Pattern: ^[A-Za-z0-9._/-]+$.  |
| `state` | string |  | USPS code (CA), state name (California) or Justia slug (new-york). All 50 states plus DC, PR, GU and VI.  |

## Details

This API retrieves a single structural level of a state's statutory code from Justia, returning codes and titles for the newest edition or the subdivisions within a given path. It accepts either a state identifier with an optional relative path, or a direct Justia listing URL. Responses include metadata for each entry such as its path, type classification, and section ranges.

### Use cases

- Enumerate the top-level statutory codes or titles available for a specific state.
- Drill down through parts, chapters, or articles to locate individual statute sections.
- Resolve a Justia listing URL into structured API paths and entry lists.
- Discover the exact section paths required to fetch full text using [law-justia/statutes-statute-section](statutes-statute-section.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/law-justia/statutes-statute-browse" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"state": "california"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | No | Justia codes path below /codes/, with or without the state prefix, e.g. code-pen or california/code-pen/part-1. Omit to list the state's codes. Pattern: ^[A-Za-z0-9._/-]+$. |
| `state` | string | No | USPS code (CA), state name (California) or Justia slug (new-york). All 50 states plus DC, PR, GU and VI. |
| `url` | string | No | A law.justia.com/codes/ listing URL, e.g. https://law.justia.com/codes/mississippi/title-57/chapter-75/. Mutually exclusive with state/path. Pattern: ^https?://(www\.)?law\.justia\.com/codes/[A-Za-z0-9._/-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breadcrumbs": [
    {
      "name": "Justia",
      "path": null,
      "url": null
    }
  ],
  "count": 29,
  "entries": [
    {
      "kind": "container",
      "name": "Business and Professions Code - BPC",
      "path": "california/code-bpc",
      "range_end": null,
      "range_start": null,
      "url": "https://law.justia.com/codes/california/code-bpc/"
    }
  ],
  "has_section_text": false,
  "observed_at_ms": 1798442351674,
  "path": "california/2025",
  "requests": 2,
  "source_url": "https://law.justia.com/codes/california/2025/",
  "state": "california",
  "title": "2025 California Codes, California Laws and California Statutes",
  "year": 2025
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of child entries returned at the current code level. |
| `entries[].kind` | The classification of the entry, such as 'container', 'section', or 'text'. |
| `entries[].name` | The display title or description of the code, chapter, or section. |
| `entries[].path` | The relative Justia code path identifying the entry. |
| `entries[].url` | The full canonical Justia web URL for the entry. |
| `has_section_text` | A boolean indicating whether readable statutory section text is present on the current page. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the data was retrieved. |
| `state` | The normalized Justia slug of the state or territory. |
| `year` | The four-digit calendar year edition of the statutory code. |

### Notes

- The `url` parameter is mutually exclusive with `state` and `path`.
- When `path` is omitted, the endpoint defaults to listing the top-level codes of the state's most recent edition.
- The `state` parameter accepts two-letter USPS abbreviations, full state names, or Justia slugs for all 50 states, DC, PR, GU, and VI.
- Use the paths found in `entries[].path` to retrieve full legal text via [law-justia/statutes-statute-section](statutes-statute-section.md).
- Data comes from Justia Law and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/law-justia/statutes-statute-browse.json`](../../../catalog/models/law-justia/statutes-statute-browse.json) · Store page: https://www.sandbase.ai/model/law-justia/statutes-statute-browse
