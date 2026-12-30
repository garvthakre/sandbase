# Zockify Class Guide API: pricing, parameters and code examples

`zockify/class-guide` · data API · Zockify · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zockify.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zockify%2Fclass-guide#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answer what changed for a class in WoW Forever, which talents are new or gone, or whether Zockify has published builds for it yet.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zockify%2Fclass-guide#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zockify%2Fclass-guide#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zockify/class-guide", "class": "druid"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zockify/class-guide', {'class': 'druid'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zockify/class-guide", {
  "class": "druid"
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
	result, err := c.Run(ctx, "zockify/class-guide", sandbase.Params{
		"class": "druid",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/zockify/class-guide` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `class` | string | yes | WoW Forever class.  |

## Details

This API returns Zockify's World of Warcraft Forever class guide data, including class summaries, gameplay guide sections, and lists of added or removed talents. It requires a single request parameter specifying the class name.

### Use cases

- Check what mechanics and abilities have changed for a specific class in WoW Forever.
- Retrieve added or removed talent spell IDs compared to WoW Classic.
- Verify whether Zockify has published builds and leveling recommendations for a class.
- Extract class-specific features, such as shapeshifting forms or racial options.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zockify/class-guide" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"class": "druid"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `class` | string | Yes | WoW Forever class. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "class": "druid",
  "new_talents": [],
  "note": null,
  "observed_at_ms": 1798474544443,
  "removed_talents": [],
  "sections": [
    {
      "heading": "Druid Builds in WoW Forever",
      "items": [],
      "paragraphs": [
        "Use the leveling guide for Feral or Balance progression. At level 60, choose a build for damage, tanking or healing. Each endgame guide includes talents, rai..."
      ]
    }
  ],
  "summary": "WoW Forever Druid changes include weapon damage scaling in Cat and Bear forms, an out-of-combat resurrection, and new tools for every role. In this WoW Forev...",
  "title": "WoW Forever Druid",
  "updated_at": "2026-12-17T11:43:27+00:00",
  "url": "https://www.zockify.com/forever/druid/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `class` | The queried class name in lowercase, such as 'druid'. |
| `title` | The main page title of the class guide. |
| `summary` | A brief overview describing major changes and playstyle updates for the class in WoW Forever. |
| `new_talents` | A list of talents added to the class in WoW Forever. |
| `removed_talents` | A list of Classic talents that were removed for the class in WoW Forever. |
| `sections[].heading` | The title of a guide section, such as builds or class forms. |
| `sections[].paragraphs[]` | An individual paragraph of text within a guide section. |
| `updated_at` | An ISO 8601 timestamp indicating when the guide was last updated on Zockify. |
| `observed_at_ms` | A Unix timestamp in milliseconds indicating when this guide snapshot was recorded. |

### Notes

- Provide the `class` parameter as a standard lowercase string (e.g., 'druid', 'warrior').
- The `new_talents` and `removed_talents` arrays may be empty if the class has not received standalone talent adjustments or if changes are documented only within `sections`.
- To look up raw talent tree structures and spell identifiers, use [zockify/talents](talents.md).
- Data comes from Zockify and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zockify/class-guide.json`](../../../catalog/models/zockify/class-guide.json) · Store page: https://www.sandbase.ai/model/zockify/class-guide
