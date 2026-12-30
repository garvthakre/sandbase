# Justia Law Statutes Statute Section API: pricing, parameters and code examples

`law-justia/statutes-statute-section` · data API · Justia Law · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/justia-law.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=law-justia%2Fstatutes-statute-section#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Current text of one statute section from Justia, identified by a pasted law.justia.com/codes/ section `url`, by `state` plus Justia codes `path` (from statute_browse), or by `state`, `code` and `section` number as…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=law-justia%2Fstatutes-statute-section#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=law-justia%2Fstatutes-statute-section#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "law-justia/statutes-statute-section", "url": "https://law.justia.com/codes/mississippi/title-57/chapter-75/section-57-75-5/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('law-justia/statutes-statute-section', {'url': 'https://law.justia.com/codes/mississippi/title-57/chapter-75/section-57-75-5/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("law-justia/statutes-statute-section", {
  "url": "https://law.justia.com/codes/mississippi/title-57/chapter-75/section-57-75-5/"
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
	result, err := c.Run(ctx, "law-justia/statutes-statute-section", sandbase.Params{
		"url": "https://law.justia.com/codes/mississippi/title-57/chapter-75/section-57-75-5/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/law-justia/statutes-statute-section` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A law.justia.com/codes/ section URL, e.g. https://law.justia.com/codes/mississippi/title-57/chapter-75/section-57-75-5/. Mutually exclusive with state/path/code/section. Pattern:…  |
| `code` | string |  | First path segment under the state on Justia: code-pen (California Penal Code), penal-code (Texas), title-18 (Colorado), pen (New York). Pattern: ^[A-Za-z0-9._-]+$.  |
| `path` | string |  | Justia codes path of the section, e.g. california/code-pen/part-1/title-13/chapter-5/section-484. Mutually exclusive with code/section. Pattern: ^[A-Za-z0-9._/-]+$.  |
| `state` | string |  | USPS code (CA), state name (California) or Justia slug (new-york).  |
| `section` | string |  | Section number as cited: 484, 31.03, 18-4-401, 155.25.  |
| `include_html` | boolean |  | Also return the section's inner HTML.  |
| `max_requests` | number |  | Upper bound on Justia pages fetched while resolving code/section.  |

## Details

This API retrieves the current text and metadata of a single state statute section published on Justia. It accepts a direct Justia section URL, a state and path, or a state combined with a code slug and cited section number. Returned data includes the full statutory text, standard citation, navigation breadcrumbs, and URLs for neighboring sections.

### Use cases

- Look up the current statutory language for a specific cited section, such as California Penal Code 484.
- Display the full text and breadcrumb hierarchy of a statute section using a direct Justia URL.
- Navigate incrementally through sequential statute sections using previous and next section links.
- Extract statutory text alongside optional raw HTML for legal compliance analysis and indexing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/law-justia/statutes-statute-section" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://law.justia.com/codes/mississippi/title-57/chapter-75/section-57-75-5/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | No | First path segment under the state on Justia: code-pen (California Penal Code), penal-code (Texas), title-18 (Colorado), pen (New York). Pattern: ^[A-Za-z0-9._-]+$. |
| `include_html` | boolean | No | Also return the section's inner HTML. |
| `max_requests` | number | No | Upper bound on Justia pages fetched while resolving code/section. |
| `path` | string | No | Justia codes path of the section, e.g. california/code-pen/part-1/title-13/chapter-5/section-484. Mutually exclusive with code/section. Pattern: ^[A-Za-z0-9._/-]+$. |
| `section` | string | No | Section number as cited: 484, 31.03, 18-4-401, 155.25. |
| `state` | string | No | USPS code (CA), state name (California) or Justia slug (new-york). |
| `url` | string | No | A law.justia.com/codes/ section URL, e.g. https://law.justia.com/codes/mississippi/title-57/chapter-75/section-57-75-5/. Mutually exclusive with state/path/code/section. Pattern: ^https?://(www\.)?law\.justia\.com/codes/[A-Za-z0-9._/-]+$. |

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
  "citation": "Mississippi Code § 57-75-5",
  "heading": "Definitions [Repealed effective July 1, 2027]",
  "html": null,
  "next_section_url": "https://law.justia.com/codes/mississippi/title-57/chapter-75/section-57-75-7/",
  "observed_at_ms": 1798442361001,
  "path": "mississippi/title-57/chapter-75/section-57-75-5",
  "previous_section_url": "https://law.justia.com/codes/mississippi/title-57/chapter-75/section-57-75-3/",
  "requested_code": null,
  "requested_section": null,
  "requests": 1,
  "resolved_via": "path",
  "source_url": "https://law.justia.com/codes/mississippi/title-57/chapter-75/section-57-75-5/",
  "state": "mississippi",
  "text": "Words and phrases used in this chapter shall have meanings as follows, unless the context clearly indicates a different meaning:\n(a) “Act” means the Mississi...",
  "year": 2025
}
```

### Response fields

| Field | Meaning |
|---|---|
| `citation` | The formal statutory citation, including the jurisdiction code name and section symbol. |
| `heading` | The section title or subject heading, including any active status or repeal notes. |
| `text` | The full statutory content of the section formatted as plain text with standard line breaks. |
| `html` | The inner HTML representation of the section content, or null if include_html is false. |
| `year` | The code publication or compilation year as an integer. |
| `source_url` | The canonical Justia web URL corresponding to this statute section. |
| `previous_section_url` | The Justia URL of the preceding section in the statutory sequence, or null if none exists. |
| `next_section_url` | The Justia URL of the subsequent section in the statutory sequence, or null if none exists. |
| `breadcrumbs[]` | An array of hierarchy objects containing the parent levels leading to this section. |
| `resolved_via` | The method used to locate the statute, such as direct 'path' resolution or hierarchical traversal. |

### Notes

- You can identify statutes by direct `url`, by `state` and `path`, or by `state`, `code`, and `section`; states like New York, Delaware, North Carolina, Maine, Vermont, and Massachusetts require `path` or `url`.
- When providing `code` and `section`, the API traverses the hierarchy up to the limit defined by `max_requests` (default 16).
- To discover valid state slugs, use [law-justia/statutes-states](statutes-states.md), and to browse hierarchically for a section's path, use [law-justia/statutes-statute-browse](statutes-statute-browse.md).
- Data comes from Justia Law and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/law-justia/statutes-statute-section.json`](../../../catalog/models/law-justia/statutes-statute-section.json) · Store page: https://www.sandbase.ai/model/law-justia/statutes-statute-section
