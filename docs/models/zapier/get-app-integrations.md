# Zapier App Integration Directory Triggers and Actions API: pricing, parameters and code examples

`zapier/get-app-integrations` · data API · Zapier App Integration Directory · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zapier-app-integration-directory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zapier%2Fget-app-integrations#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking exactly which triggers, report actions, search actions, and pre-built Zap templates an app supports on Zapier.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zapier%2Fget-app-integrations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zapier%2Fget-app-integrations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zapier/get-app-integrations", "slug": "google-sheets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zapier/get-app-integrations', {'slug': 'google-sheets'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zapier/get-app-integrations", {
  "slug": "google-sheets"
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
	result, err := c.Run(ctx, "zapier/get-app-integrations", sandbase.Params{
		"slug": "google-sheets",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/zapier/get-app-integrations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Zapier app slug (e.g. slack, gmail, notion, hubspot).  |
| `include_hidden` | boolean |  | Whether to include hidden/legacy triggers and actions (default false).  |

## Details

This API returns the automation capabilities of a Zapier app, including its available triggers, actions, search actions, authentication type, and featured Zap templates. It requires an app slug identifier and accepts an optional boolean flag to include legacy or hidden items.

### Use cases

- Auditing which triggers and actions an application supports before designing workflow integrations.
- Displaying relevant pre-built Zap templates and recipe links inside a partner software dashboard.
- Determining whether an application supports instant webhook triggers or relies on polling via the hook indicator flag.
- Checking the authentication method required to connect an application account to Zapier.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zapier/get-app-integrations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "google-sheets"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_hidden` | boolean | No | Whether to include hidden/legacy triggers and actions (default false). |
| `slug` | string | Yes | Zapier app slug (e.g. slack, gmail, notion, hubspot). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action_count": 21,
  "actions": [
    {
      "action_type": "write",
      "help_text": "Create a new column in a specific spreadsheet.",
      "is_hidden": false,
      "is_hook": false,
      "is_important": false,
      "key": "add_column",
      "label": "Create Spreadsheet Column"
    }
  ],
  "auth_type": "oauth",
  "search_count": 8,
  "searches": [
    {
      "action_type": "search",
      "help_text": "Find up to 500 rows based on a column and value as line items.",
      "is_hidden": false,
      "is_hook": false,
      "is_important": false,
      "key": "find_many_rows",
      "label": "Lookup Spreadsheet Rows (Advanced)"
    }
  ],
  "slug": "google-sheets",
  "source_url": "https://zapier.com/apps/google-sheets/integrations",
  "trigger_count": 7,
  "triggers": [
    {
      "action_type": "read",
      "help_text": "Triggers when a new row is added to the bottom of a Google Team Drive spreadsheet.",
      "is_hidden": false,
      "is_hook": false,
      "is_important": false,
      "key": "new_row",
      "label": "New Spreadsheet Row (Team Drive)"
    }
  ],
  "zap_templates": [
    {
      "apps": [
        "gmail"
      ],
      "description": "Often it's helpful to store, backup and organize emails matching certain characteristics to a Google Spreadsheet. This Gmail Google Sheets integration makes ...",
      "id": "696f40ba-d163-468b-b1e1-b1164689a468",
      "title": "Save new Gmail emails matching certain traits to a Google Spreadsheet",
      "url": "https://zapier.com/apps/gmail/integrations/google-sheets/2618/save-new-gmail-emails-matching-certain-traits-to-a-google-spreadsheet"
    }
  ],
  "zap_templates_total": 9304
}
```

### Response fields

| Field | Meaning |
|---|---|
| `slug` | The unique URL identifier for the Zapier app. |
| `auth_type` | The authentication protocol used by the app, such as oauth. |
| `trigger_count` | The total number of triggers available for this app. |
| `triggers[].is_hook` | Indicates whether the trigger event uses instant webhooks (true) or polling (false). |
| `actions[].key` | The internal programmatic key identifier for the action. |
| `actions[].label` | The human-readable display title of the action. |
| `searches[].help_text` | The description explaining what records the search operation queries and returns. |
| `zap_templates[].apps[]` | Zapier app slug identifiers included in the pre-built template workflow. |
| `zap_templates_total` | The total count of public Zap templates available that feature this application. |

### Notes

- App slugs can be discovered using [zapier/list-apps](list-apps.md) or verified with [zapier/get-app](get-app.md).
- Setting `include_hidden` to true includes legacy, deprecated, or unlisted triggers and actions that default to false.
- The `zap_templates` array returns a curated subset of popular templates, while `zap_templates_total` provides the overall count.
- Data comes from Zapier App Integration Directory and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zapier/get-app-integrations.json`](../../../catalog/models/zapier/get-app-integrations.json) · Store page: https://www.sandbase.ai/model/zapier/get-app-integrations
