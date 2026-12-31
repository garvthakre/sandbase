# DoD SBIR/STTR topics Requirement Details API: pricing, parameters and code examples

`dodsbirsttr-mil/get-topic` · data API · DoD SBIR/STTR topics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dod-sbir-sttr-topics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dodsbirsttr-mil%2Fget-topic#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read a topic's requirements after a search, or jump straight to a known topic number such as N241-032.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dodsbirsttr-mil%2Fget-topic#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dodsbirsttr-mil%2Fget-topic#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dodsbirsttr-mil/get-topic", "topic_id": "001aee34630d47ebb0765400165e41fc_85359"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dodsbirsttr-mil/get-topic', {'topic_id': '001aee34630d47ebb0765400165e41fc_85359'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dodsbirsttr-mil/get-topic", {
  "topic_id": "001aee34630d47ebb0765400165e41fc_85359"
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
	result, err := c.Run(ctx, "dodsbirsttr-mil/get-topic", sandbase.Params{
		"topic_id": "001aee34630d47ebb0765400165e41fc_85359",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dodsbirsttr-mil/get-topic` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `topic_id` | string |  | Site topicId from search_topics. Pattern: ^[0-9a-f]{32}_[0-9]{1,10}$.  |
| `topic_code` | string |  | Human topic number, e.g. N241-032. Exactly one of topic_id or topic_code. Pattern: ^[A-Za-z0-9][A-Za-z0-9.-]{3,30}$.  |

## Details

This endpoint returns the full details and requirements for a single DoD SBIR/STTR solicitation topic. Requests require exactly one identifier: either an internal `topic_id` or a standard human-readable `topic_code`. The response includes formatted HTML content for the topic's objectives and phase requirements, along with compliance flags and references.

### Use cases

- Load complete Phase I, II, and III research and development requirements for a proposal draft.
- Verify ITAR restrictions and required CMMC cybersecurity levels for a target topic.
- Retrieve literature citations and external technical references tied to a specific solicitation.
- Directly inspect topic requirements using a known topic number like N241-032 without running a full search.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dodsbirsttr-mil/get-topic" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"topic_id": "001aee34630d47ebb0765400165e41fc_85359"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `topic_code` | string | No | Human topic number, e.g. N241-032. Exactly one of topic_id or topic_code. Pattern: ^[A-Za-z0-9][A-Za-z0-9.-]{3,30}$. |
| `topic_id` | string | No | Site topicId from search_topics. Pattern: ^[0-9a-f]{32}_[0-9]{1,10}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cmmc_level": null,
  "description_html": "<p>Landing Craft, Air Cushion (LCAC) and Ship-to-Shore Connector (SSC) are Air Cushion Vehicles (ACVs), or &ldquo;hovercraft&rdquo;, providing amphibious tra...",
  "focus_areas": [
    "Sustainment & Logistics"
  ],
  "itar": false,
  "keywords": [
    "Air Cushion Vehicle (ACV); Ship-to-Shore Connector (SSC); Landing Craft; Air Cushion (LCAC); Foreign Object Debris; High Velocity Airflow"
  ],
  "objective_html": "<p>Develop coatings suitable for metal and marine composites to improve durability, decrease maintenance time and costs, and improve craft operational availa...",
  "observed_at_ms": 1798476772472,
  "phase1_html": "<p>Develop a concept for erosion prevention for ACVs that meets the requirements as described above. Demonstrate the feasibility of the concept in meeting Na...",
  "phase2_html": "<p>Based on the results of the Phase I effort and the Phase II Statement of Work (SOW), develop and deliver an erosion prevention application that meets the ...",
  "phase3_html": "<p>Support the Navy in transitioning the erosion prevention application for use on the ACV program. The satisfactory ACV erosion prevention method will have ...",
  "references": [
    {
      "title_html": "<p>Brunton, J.H. &ldquo;A Discussion on Deformation of Solids by the Impact of Liquids, and its Relation to Rain Damage in Aircraft and Missiles, to Blade Er...",
      "type": "REFERENCE_TEXT",
      "upload_id": null,
      "url": null
    }
  ],
  "source_url": "https://www.dodsbirsttr.mil/topics/api/public/topics/001aee34630d47ebb0765400165e41fc_85359/details",
  "summary": null,
  "technology_areas": [
    "None"
  ],
  "topic_code": null,
  "topic_id": "001aee34630d47ebb0765400165e41fc_85359"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `topic_id` | The unique internal identifier for the topic, formatted as a 32-character hex hash followed by an underscore and numeric ID. |
| `topic_code` | The standard human-readable solicitation topic code, such as N241-032, or null if retrieved solely by internal ID. |
| `itar` | Boolean flag indicating whether the topic is subject to International Traffic in Arms Regulations (ITAR). |
| `cmmc_level` | The required Cybersecurity Maturity Model Certification level, or null if unspecified. |
| `objective_html` | The core technical goal and scope of the topic, formatted as an HTML fragment. |
| `phase1_html` | HTML-formatted statement of work and feasibility demonstration expectations for Phase I. |
| `phase2_html` | HTML-formatted development, prototype, and delivery requirements for Phase II. |
| `phase3_html` | HTML-formatted transition, commercialization, and military application goals for Phase III. |
| `references[].title_html` | HTML string containing the bibliographic citation, paper title, or document description for the reference. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when this topic data was recorded. |

### Notes

- You must provide exactly one of `topic_id` or `topic_code`; supplying both or neither will result in a validation error.
- Identifiers can be found by querying [dodsbirsttr-mil/search-topics](search-topics.md).
- Requirements and descriptions (`objective_html`, `phase1_html`, `phase2_html`, `phase3_html`) are returned as raw HTML snippets containing markup and character entities.
- Data comes from DoD SBIR/STTR topics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dodsbirsttr-mil/get-topic.json`](../../../catalog/models/dodsbirsttr-mil/get-topic.json) · Store page: https://www.sandbase.ai/model/dodsbirsttr-mil/get-topic
