# Apple Developer Documentation Reference Content API: pricing, parameters and code examples

`developer-apple/get-documentation` · data API · Apple Developer Documentation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/apple-developer-documentation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=developer-apple%2Fget-documentation#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read the API contract of a framework or symbol, the requirements of an entitlement key, or the text of a documentation article, given its path (from `search`, `list_symbols`, `list_technologies` or a pasted…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=developer-apple%2Fget-documentation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=developer-apple%2Fget-documentation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "developer-apple/get-documentation", "path": "familycontrols/familyactivitypicker"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('developer-apple/get-documentation', {'path': 'familycontrols/familyactivitypicker'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("developer-apple/get-documentation", {
  "path": "familycontrols/familyactivitypicker"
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
	result, err := c.Run(ctx, "developer-apple/get-documentation", sandbase.Params{
		"path": "familycontrols/familyactivitypicker",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/developer-apple/get-documentation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted `https://developer.apple.com/documentation/...` URL instead of `path`.  |
| `path` | string |  | Documentation path after `/documentation/`, e.g. `familycontrols`, `familycontrols/familyactivitypicker`, `familycontrols/authorizationcenter/requestauthorization(for:)`,…  |

## Details

Returns structured documentation for an Apple framework, API symbol, article, or configuration key using DocC render data. It requires either a documentation path relative to `/documentation/` or a full documentation page URL.

### Use cases

- Look up Swift or Objective-C declarations and platform availability versions for a symbol.
- Parse flattened article text and code listings to generate reference guides.
- Inspect protocol conformances and inheritance hierarchies for types.
- Extract requirements and value types for entitlement keys and Info.plist entries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/developer-apple/get-documentation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "familycontrols/familyactivitypicker"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | No | Documentation path after `/documentation/`, e.g. `familycontrols`, `familycontrols/familyactivitypicker`, `familycontrols/authorizationcenter/requestauthorization(for:)`, `bundleresources/entitlements/com.apple.developer.family-controls`. Case-insensitive; a leading `/documentation/` is accepted. Provide either `path` or `url`. |
| `url` | string | No | A pasted `https://developer.apple.com/documentation/...` URL instead of `path`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "abstract": "A view in which users specify applications, web domains, and categories without revealing their choices to the app.",
  "available_locales": [
    "de-DE"
  ],
  "breadcrumbs": [
    {
      "abstract": null,
      "beta": false,
      "deprecated": false,
      "kind": "technologies",
      "path": "technologies",
      "role": "overview",
      "title": "Technologies",
      "url": "https://developer.apple.com/documentation/technologies"
    }
  ],
  "content": [
    {
      "language": null,
      "level": 2,
      "text": "Overview",
      "type": "heading"
    }
  ],
  "declarations": [
    {
      "code": "@MainActor @preconcurrency struct FamilyActivityPicker",
      "languages": [
        "swift"
      ],
      "platforms": [
        "iOS"
      ]
    }
  ],
  "external_id": "s:14FamilyControls0A14ActivityPickerV",
  "interface_language": "swift",
  "kind": "symbol",
  "modules": [
    "Family Controls"
  ],
  "observed_at_ms": 1798442295570,
  "parameters": [],
  "path": "familycontrols/familyactivitypicker",
  "platforms": [
    {
      "beta": null,
      "deprecated": null,
      "deprecated_at": null,
      "introduced_at": "15.0",
      "name": "iOS",
      "unavailable": null
    }
  ],
  "plist_key": null,
  "relationships": [
    {
      "items": [
        {
          "abstract": "A thread-safe type whose values can be shared across arbitrary concurrent contexts without introducing a risk of data races.",
          "beta": false,
          "deprecated": false,
          "kind": "symbol",
          "path": "swift/sendable",
          "role": "symbol",
          "title": "Sendable",
          "url": "https://developer.apple.com/documentation/swift/sendable"
        }
      ],
      "title": "Conforms To",
      "type": "conformsTo"
    }
  ],
  "role": "symbol",
  "role_heading": "Structure",
  "see_also": [
    {
      "items": [
        {
          "abstract": "A collection of applications, categories, and web domains selected by the user.",
          "beta": false,
          "deprecated": false,
          "kind": "symbol",
          "path": "familycontrols/familyactivityselection",
          "role": "symbol",
          "title": "FamilyActivitySelection",
          "url": "https://developer.apple.com/documentation/familycontrols/familyactivityselection"
        }
      ],
      "title": "Activity selections"
    }
  ],
  "source_url": "https://developer.apple.com/tutorials/data/documentation/familycontrols/familyactivitypicker.json",
  "symbol_kind": "struct",
  "title": "FamilyActivityPicker",
  "topics": [
    {
      "abstract": null,
      "items": [
        {
          "abstract": "Creates a new activity picker.",
          "beta": false,
          "deprecated": false,
          "kind": "symbol",
          "path": "familycontrols/familyactivitypicker/init(selection:)",
          "role": "symbol",
          "title": "init(selection:)",
          "url": "https://developer.apple.com/documentation/familycontrols/familyactivitypicker/init(selection:)"
        }
      ],
      "title": "Creating activity pickers"
    }
  ],
  "unresolved_references": 0,
  "url": "https://developer.apple.com/documentation/familycontrols/familyactivitypicker",
  "variants": [
    {
      "language": "swift",
      "path": "familycontrols/familyactivitypicker"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The primary display name of the documented symbol, article, or technology. |
| `kind` | The general category of the documentation page, such as `symbol`, `article`, or `technologies`. |
| `symbol_kind` | The specific programming construct represented, such as `struct`, `class`, or `method`. |
| `external_id` | The unique Unified Symbol Resolution (USR) identifier string for the symbol. |
| `declarations[].code` | The raw code string displaying the declaration signature across supported languages. |
| `platforms[].introduced_at` | The minimum operating system version string where the symbol or feature became available. |
| `content[].text` | The flattened documentation body text contained within paragraphs, code blocks, or headings. |
| `relationships[].items[].title` | The name of a related symbol grouped under relationship categories such as conformances or inheritance. |
| `topics[].items[].path` | The relative documentation subpath for associated methods, properties, or child articles. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the documentation payload was recorded. |

### Notes

- Pass either `path` (case-insensitive, optional leading `/documentation/`) or `url` containing a developer.apple.com link.
- Paths can be discovered by querying [developer-apple/search](search.md) or listing frameworks via [developer-apple/list-technologies](list-technologies.md).
- Invalid or non-existent documentation paths return a `not_found` error.
- Data comes from Apple Developer Documentation and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/developer-apple/get-documentation.json`](../../../catalog/models/developer-apple/get-documentation.json) · Store page: https://www.sandbase.ai/model/developer-apple/get-documentation
