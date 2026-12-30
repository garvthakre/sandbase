# Cornell LII Get State Regulation API: pricing, parameters and code examples

`law-cornell-edu/get-state-regulation` · data API · Cornell LII · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cornell-lii.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=law-cornell-edu%2Fget-state-regulation#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull state administrative regulations in Markdown with citations, breadcrumbs, and amendment notes using an LII URL or a state slug and page identifier.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=law-cornell-edu%2Fget-state-regulation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=law-cornell-edu%2Fget-state-regulation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "law-cornell-edu/get-state-regulation", "url": "https://www.law.cornell.edu/regulations/maine/06-096-C-M-R-ch-375-SS-10"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('law-cornell-edu/get-state-regulation', {'url': 'https://www.law.cornell.edu/regulations/maine/06-096-C-M-R-ch-375-SS-10'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("law-cornell-edu/get-state-regulation", {
  "url": "https://www.law.cornell.edu/regulations/maine/06-096-C-M-R-ch-375-SS-10"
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
	result, err := c.Run(ctx, "law-cornell-edu/get-state-regulation", sandbase.Params{
		"url": "https://www.law.cornell.edu/regulations/maine/06-096-C-M-R-ch-375-SS-10",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/law-cornell-edu/get-state-regulation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Page id, the last URL segment, e.g. '06-096-C-M-R-ch-375-SS-10'.  |
| `url` | string |  | LII state regulation page URL, e.g. https://www.law.cornell.edu/regulations/maine/06-096-C-M-R-ch-375-SS-10.  |
| `state` | string |  | LII state slug as in the URL, e.g. 'maine', 'texas', 'new_york'; pass with id.  |
| `offset` | number |  | Character offset into the section text (default 0); pass the previous call's next_offset to continue.  |
| `max_chars` | number |  | Characters of Markdown text to return (default 50000). Long sections (some CFR sections exceed 250,000 characters) are paged with offset.  |

## Details

This API retrieves a single state administrative regulation from the Cornell Legal Information Institute (LII) collection, returning its citation, heading, breadcrumbs, and text as Markdown. A request requires either a complete LII regulation URL or both a state slug and page identifier. It also includes amendment history notes and character-level pagination offsets for long regulations.

### Use cases

- Retrieve state agency rules, such as environmental standards or licensing requirements, for legal research and compliance.
- Extract structured text and metadata from a pasted law.cornell.edu/regulations URL.
- Extract regulatory hierarchy path segments to identify parent departments, divisions, or chapters.
- Monitor regulatory language and historical amendment notes across quarterly refreshed state administrative codes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/law-cornell-edu/get-state-regulation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.law.cornell.edu/regulations/maine/06-096-C-M-R-ch-375-SS-10"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | Page id, the last URL segment, e.g. '06-096-C-M-R-ch-375-SS-10'. |
| `max_chars` | number | No | Characters of Markdown text to return (default 50000). Long sections (some CFR sections exceed 250,000 characters) are paged with offset. |
| `offset` | number | No | Character offset into the section text (default 0); pass the previous call's next_offset to continue. |
| `state` | string | No | LII state slug as in the URL, e.g. 'maine', 'texas', 'new_york'; pass with id. |
| `url` | string | No | LII state regulation page URL, e.g. https://www.law.cornell.edu/regulations/maine/06-096-C-M-R-ch-375-SS-10. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breadcrumbs": [
    {
      "name": "State Regulations",
      "url": "https://www.law.cornell.edu/regulations"
    }
  ],
  "chars": 65261,
  "citation": "06-096 C.M.R. ch. 375, § 10",
  "code_name": "Maine Code of Rules",
  "heading": "Control of Noise",
  "id": "06-096-C-M-R-ch-375-SS-10",
  "next_offset": 50000,
  "notes": [],
  "observed_at_ms": 1798442463084,
  "offset": 0,
  "page_title": "06-096 C.M.R. ch. 375, § 10 - Control of Noise",
  "state": "maine",
  "status": null,
  "text": "A. **Preamble**. The Department recognizes that the construction, operation and maintenance of developments may cause excessive noise that could degrade the ...",
  "truncated": true,
  "url": "https://www.law.cornell.edu/regulations/maine/06-096-C-M-R-ch-375-SS-10"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `citation` | The standard administrative legal citation for the rule or section. |
| `heading` | The title or subject heading of the regulation section. |
| `breadcrumbs[]` | Ordered list of parent regulatory levels leading to the section, such as the state code, department, and chapter. |
| `breadcrumbs[].url` | The LII web URL corresponding to a parent level in the regulatory hierarchy. |
| `text` | The content of the regulation section formatted as Markdown. |
| `chars` | The total character length of the complete regulation text. |
| `truncated` | A boolean indicating whether the returned text was cut off by the max_chars limit. |
| `next_offset` | The character index to provide in the offset parameter of a subsequent call to retrieve the next text segment, or null if complete. |

### Notes

- Specify the target regulation using either the full `url` parameter or both `state` and `id`.
- Responses return up to 50,000 characters by default; when `truncated` is true, pass `next_offset` into the `offset` parameter of a follow-up request to page through remaining text.
- To find sibling sections or browse the surrounding regulatory structure, pass a URL from `breadcrumbs[].url` to [law-cornell-edu/list-contents](list-contents.md).
- Data comes from Cornell LII and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/law-cornell-edu/get-state-regulation.json`](../../../catalog/models/law-cornell-edu/get-state-regulation.json) · Store page: https://www.sandbase.ai/model/law-cornell-edu/get-state-regulation
