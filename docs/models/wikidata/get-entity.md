# Wikidata Entity Details API: pricing, parameters and code examples

`wikidata/get-entity` · data API · Wikidata · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wikidata.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wikidata%2Fget-entity#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Entity facts for a company or brand: the Wikidata item, official website, identifiers (LEI, CIK, X/LinkedIn/Facebook handles, Crunchbase, ...), Wikipedia sitelinks and how richly the item is described.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wikidata%2Fget-entity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wikidata%2Fget-entity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wikidata/get-entity", "id": "Q116758847"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wikidata/get-entity', {'id': 'Q116758847'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wikidata/get-entity", {
  "id": "Q116758847"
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
	result, err := c.Run(ctx, "wikidata/get-entity", sandbase.Params{
		"id": "Q116758847",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wikidata/get-entity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Wikidata entity id: an item `Q312` or a property `P856`. A pasted `https://www.wikidata.org/wiki/Q312`, `/wiki/Property:P856` or `http://www.wikidata.org/entity/Q312` URL is accepted too.  |
| `site` | string |  | Alternative to `id`: a Wikimedia site id (`enwiki`, `dewiki`, `frwikiquote`) whose article `title` names the item. Requires `title`. Pattern: ^[a-z][a-z0-9_]{2,40}$.  |
| `sites` | array |  | Sitelinks to return (default `["enwiki"]`, at most 20). `["*"]` returns all of them.  |
| `title` | string |  | Alternative to `id`: the article title on `site`, e.g. `Apple Inc.`. Requires `site`.  |
| `languages` | array |  | Languages for labels, descriptions, aliases and property labels (default `["en"]`, at most 10). Wikidata returns only the languages that exist on the entity.  |
| `include_property_labels` | boolean |  | Resolve a label (first requested language) for every identifier property with extra batched `wbgetentities` calls (default true). Set false to save requests on very large items.  |

## Details

This API retrieves a structured summary of a single Wikidata item or property using its entity ID or a Wikipedia article title and site code. It returns localized labels, descriptions, aliases, official websites, external identifier statements, sitelinks, and statement counts. The payload also includes an inventory of present property IDs to facilitate deeper lookups.

### Use cases

- Verify entity existence and gather core organizational data such as official websites and LEI codes.
- Resolve a Wikipedia article title to its underlying Wikidata item and associated metadata.
- Extract social media handles and registry identifiers linked to a company or public figure.
- Discover available property IDs on an item before querying specific claim details.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wikidata/get-entity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "Q116758847"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | Wikidata entity id: an item `Q312` or a property `P856`. A pasted `https://www.wikidata.org/wiki/Q312`, `/wiki/Property:P856` or `http://www.wikidata.org/entity/Q312` URL is accepted too. |
| `include_property_labels` | boolean | No | Resolve a label (first requested language) for every identifier property with extra batched `wbgetentities` calls (default true). Set false to save requests on very large items. |
| `languages` | array<string> | No | Languages for labels, descriptions, aliases and property labels (default `["en"]`, at most 10). Wikidata returns only the languages that exist on the entity. |
| `site` | string | No | Alternative to `id`: a Wikimedia site id (`enwiki`, `dewiki`, `frwikiquote`) whose article `title` names the item. Requires `title`. Pattern: ^[a-z][a-z0-9_]{2,40}$. |
| `sites` | array<string> | No | Sitelinks to return (default `["enwiki"]`, at most 20). `["*"]` returns all of them. |
| `title` | string | No | Alternative to `id`: the article title on `site`, e.g. `Apple Inc.`. Requires `site`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "aliases": {
    "en": [
      "Anthropic Public Benefit Corporation"
    ]
  },
  "concept_uri": "http://www.wikidata.org/entity/Q116758847",
  "datatype": null,
  "descriptions": {
    "en": "American artificial intelligence corporation"
  },
  "entity_data_url": "https://www.wikidata.org/wiki/Special:EntityData/Q116758847.json",
  "id": "Q116758847",
  "identifier_count": 39,
  "identifiers": [
    {
      "property": "P11245",
      "property_label": "YouTube handle",
      "rank": "normal",
      "value": "anthropic-ai"
    }
  ],
  "instance_of": [
    "Q4830453"
  ],
  "labels": {
    "en": "Anthropic"
  },
  "last_revision_id": 2585320410,
  "modified": "2026-12-21T16:52:19Z",
  "observed_at_ms": 1798442323578,
  "official_websites": [
    {
      "language": "Q1860",
      "rank": "normal",
      "url": "https://www.anthropic.com/"
    }
  ],
  "page_id": 111524281,
  "property_count": 78,
  "property_ids": [
    "P101"
  ],
  "sitelink_count": 1,
  "sitelinks": [
    {
      "badges": [],
      "site": "enwiki",
      "title": "Anthropic",
      "url": "https://en.wikipedia.org/wiki/Anthropic"
    }
  ],
  "source_url": "https://www.wikidata.org/w/api.php?action=wbgetentities&ids=Q116758847&props=info%7Clabels%7Cdescriptions%7Caliases%7Cclaims%7Csitelinks%2Furls&languages=en&...",
  "statement_count": 125,
  "type": "item",
  "url": "https://www.wikidata.org/wiki/Q116758847",
  "wikipedia_url": "https://en.wikipedia.org/wiki/Anthropic"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique Wikidata identifier for the entity, such as Q116758847 for an item or P856 for a property. |
| `labels` | A map of language codes to the entity's primary display names. |
| `official_websites[].url` | The URL of an official website recorded on property P856. |
| `identifiers[].property` | The property ID representing an external identifier, such as P1278 for Legal Entity Identifier. |
| `identifiers[].value` | The raw identifier string or handle associated with the external ID property. |
| `instance_of[]` | List of Wikidata entity IDs representing the classes or types the entity belongs to (property P31). |
| `property_ids[]` | List of all Wikidata property IDs present on the entity. |
| `sitelinks[].url` | The full URL to the corresponding article on a Wikimedia project, such as English Wikipedia. |
| `statement_count` | The total number of statements across all properties recorded on the entity. |
| `modified` | ISO 8601 timestamp indicating when the entity was last updated on Wikidata. |

### Notes

- Lookup requires either an `id` (accepts standard IDs like `Q312` or full Wikidata URLs) or a combined `site` and `title` pair (such as `enwiki` and `Apple Inc.`).
- The `languages` array accepts up to 10 language codes (defaulting to `["en"]`), while `sites` accepts up to 20 site identifiers or `["*"]` for all available sitelinks.
- Property labels for external identifiers are resolved automatically by default; set `include_property_labels` to false to reduce upstream requests on large items.
- To retrieve complete statement records for any ID listed in `property_ids`, query [wikidata/get-claims](get-claims.md).
- Data comes from Wikidata and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wikidata/get-entity.json`](../../../catalog/models/wikidata/get-entity.json) · Store page: https://www.sandbase.ai/model/wikidata/get-entity
