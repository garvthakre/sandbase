# Cornell LII Get Us Code Section API: pricing, parameters and code examples

`law-cornell-edu/get-us-code-section` · data API · Cornell LII · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cornell-lii.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=law-cornell-edu%2Fget-us-code-section#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get United States Code section text in Markdown and statutory metadata using a legal citation, title and section number, or Cornell LII URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=law-cornell-edu%2Fget-us-code-section#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=law-cornell-edu%2Fget-us-code-section#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "law-cornell-edu/get-us-code-section", "citation": "25 U.S.C. § 1912"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('law-cornell-edu/get-us-code-section', {'citation': '25 U.S.C. § 1912'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("law-cornell-edu/get-us-code-section", {
  "citation": "25 U.S.C. § 1912"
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
	result, err := c.Run(ctx, "law-cornell-edu/get-us-code-section", sandbase.Params{
		"citation": "25 U.S.C. § 1912",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/law-cornell-edu/get-us-code-section` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | LII section page URL, e.g. https://www.law.cornell.edu/uscode/text/25/1912.  |
| `title` | number |  | US Code title number; pass with section.  |
| `offset` | number |  | Character offset into the section text (default 0); pass the previous call's next_offset to continue.  |
| `section` | string |  | Section number, e.g. '1912' or '2000e-2'.  |
| `citation` | string |  | Citation such as '25 U.S.C. § 1912'.  |
| `max_chars` | number |  | Characters of Markdown text to return (default 50000). Long sections (some CFR sections exceed 250,000 characters) are paged with offset.  |

## Details

This API retrieves a single section of the United States Code formatted as Markdown alongside statutory metadata and contextual navigation. Requests accept a formal legal citation, a title and section number, or a direct Cornell Legal Information Institute (LII) URL.

### Use cases

- Retrieve the operative statutory text of 42 U.S.C. § 1983 for legal analysis or brief generation.
- Resolve direct law.cornell.edu/uscode/text/ URLs into structured legal metadata and body text.
- Extract enacting public law citations and statutory history from the source credits of federal statutes.
- Navigate sequential provisions of a federal act by tracking previous and next section links.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/law-cornell-edu/get-us-code-section" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"citation": "25 U.S.C. § 1912"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `citation` | string | No | Citation such as '25 U.S.C. § 1912'. |
| `max_chars` | number | No | Characters of Markdown text to return (default 50000). Long sections (some CFR sections exceed 250,000 characters) are paged with offset. |
| `offset` | number | No | Character offset into the section text (default 0); pass the previous call's next_offset to continue. |
| `section` | string | No | Section number, e.g. '1912' or '2000e-2'. |
| `title` | number | No | US Code title number; pass with section. |
| `url` | string | No | LII section page URL, e.g. https://www.law.cornell.edu/uscode/text/25/1912. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breadcrumbs": [
    {
      "name": "U.S. Code",
      "url": "https://www.law.cornell.edu/uscode/text"
    }
  ],
  "chars": 3434,
  "citation": "25 U.S.C. § 1912",
  "heading": "Pending court proceedings",
  "next": {
    "label": "Parental rights; voluntary termination",
    "url": "https://www.law.cornell.edu/uscode/text/25/1913"
  },
  "next_offset": null,
  "notes": null,
  "observed_at_ms": 1798442464908,
  "offset": 0,
  "page_title": "25 U.S. Code § 1912 - Pending court proceedings",
  "previous": {
    "label": "Indian tribe jurisdiction over Indian child custody proceedings",
    "url": "https://www.law.cornell.edu/uscode/text/25/1911"
  },
  "section": "1912",
  "source_credit": "(Pub. L. 95–608, title I, § 102, Nov. 8, 1978, 92 Stat. 3071.)",
  "status": null,
  "text": "(a) **Notice; time for commencement of proceedings; additional time for preparation**\n\nIn any involuntary proceeding in a State court, where the court knows ...",
  "title_number": "25",
  "truncated": false,
  "url": "https://www.law.cornell.edu/uscode/text/25/1912"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `citation` | Standard legal citation string identifying the section, such as '25 U.S.C. § 1912'. |
| `heading` | The title or section heading text as published in the code. |
| `text` | Statutory body text formatted in Markdown. |
| `source_credit` | Enacting public law history and Statutes at Large references enclosed in parentheses. |
| `breadcrumbs[]` | Ordered list of hierarchical parent levels, containing the display name and URL for each level. |
| `chars` | Total character count of the returned Markdown text segment. |
| `truncated` | Boolean flag indicating whether the text was cut off by character limits and requires pagination. |
| `next_offset` | Character index to pass to offset in the next request to fetch the remaining text, or null if complete. |
| `previous` | Object containing the label and URL for the preceding statutory section in the code. |
| `observed_at_ms` | Timestamp indicating when the section was retrieved, measured in milliseconds since the Unix epoch. |

### Notes

- Sections can be located using `citation` (e.g., '25 U.S.C. § 1912'), a paired `title` and `section` parameter, or a direct LII `url`.
- Large sections default to a limit of 50,000 characters; when `truncated` is true, pass the value from `next_offset` into the `offset` parameter of subsequent calls.
- To access federal administrative rules instead of statutory code, use [law-cornell-edu/get-cfr-section](get-cfr-section.md).
- Data comes from Cornell LII and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/law-cornell-edu/get-us-code-section.json`](../../../catalog/models/law-cornell-edu/get-us-code-section.json) · Store page: https://www.sandbase.ai/model/law-cornell-edu/get-us-code-section
