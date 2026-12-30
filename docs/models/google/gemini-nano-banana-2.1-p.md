# Nano Banana 2.1 Plus API: pricing, parameters and code examples

`google/gemini-nano-banana-2.1-p` · LLM · Google · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/google.md) · [Browse by type](../../../docs/INDEX.md#llm) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=google%2Fgemini-nano-banana-2.1-p#inspect)

**Price:** $1.5 input / $7.5 output per 1M tokens · **Modes:** sync

Nano Banana 2.1 Plus supports image generation and editing with the Gemini generateContent API.

## Pricing

[Estimate text cost](https://sandbaseai.github.io/cli/text-cost/?model=google%2Fgemini-nano-banana-2.1-p&input=1000&output=200) · [估算文本费用](https://sandbaseai.github.io/cli/zh/text-cost/?model=google%2Fgemini-nano-banana-2.1-p&input=1000&output=200)

- Input **$1.5** / output **$7.5** per 1M tokens (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=google%2Fgemini-nano-banana-2.1-p#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=google%2Fgemini-nano-banana-2.1-p#sdk) first. Choose one example. Live calls may use quota or credits.

OpenAI-compatible: any OpenAI SDK works with `base_url=https://api.sandbase.ai/v1`. Anthropic (`/v1/messages`) and Gemini (`/v1beta/models/...`) formats are also accepted.

**curl**

```bash
curl https://api.sandbase.ai/v1/chat/completions \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "google/gemini-nano-banana-2.1-p", "messages": [{"role": "user", "content": "Hello"}]}'
```

**Python** · Install with `python3 -m pip install openai`.

```python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.sandbase.ai/v1", api_key=os.environ["SANDBASE_API_KEY"])
resp = client.chat.completions.create(model='google/gemini-nano-banana-2.1-p', messages=[{"role": "user", "content": "Hello"}])
print(resp.choices[0].message.content)
```

**TypeScript / JavaScript** · Install with `npm install openai` and save as `example.mjs`.

```js
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "https://api.sandbase.ai/v1", apiKey: process.env.SANDBASE_API_KEY });
const resp = await client.chat.completions.create({ model: "google/gemini-nano-banana-2.1-p", messages: [{ role: "user", content: "Hello" }] });
console.log(resp.choices[0].message.content);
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
	result, err := c.Chat(ctx, "google/gemini-nano-banana-2.1-p", []map[string]any{{"role": "user", "content": "Hello"}}, nil)
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```


Capabilities: `chat`, `vision`, `reasoning`, `image_output`
---
Machine-readable: [`catalog/models/google/gemini-nano-banana-2.1-p.json`](../../../catalog/models/google/gemini-nano-banana-2.1-p.json) · Store page: https://www.sandbase.ai/model/google/gemini-nano-banana-2.1-p
