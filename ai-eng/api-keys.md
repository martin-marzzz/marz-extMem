# API and Keys

`.env` files are plain text file store environment variables -> secrets and configuration for the code needs, and should not be hardcoded

**LLM API call** using 1. Anthropic Python SDK 2. raw HTTP

**Comparing** SDK-based and raw HTTP request/response formats for debugging

**Identify and handle** common API errors including authentication and rate limits

![How API workd](./img/api_concept.png)

## A API call elements

1. An endpoint (URL)
2. An API Key (Authentication)
3. A request body (what you want)
4. A response body (what you get back)

**API key** <- password for the API: unique string that identifies your account and authorizes requests 

**rate limit** <- they are throttling me: maximum requests per minute/hour to prevent abuse and ensure fair usage 

**Token** <- a word (in API context): a billing unit -> input and output tokens are counted and charged separately

**Streaming** <- Real-time response: getting the response word by word instead of waiting for the full response


First API call Python
```python
import os

import anthropic

client = anthropic.Anthropic()

MODEL = os.environ.get("LLM_MODEL", "claude-sonnet-5")

response = client.messages.create(
    model=MODEL,
    max_tokens=256,
    messages=[{"role": "user", "content": "What is a neural network in one sentence?"}]
)

print(response.content[0].text)
```

First API Call typescript
```TypeScript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const MODEL = process.env.LLM_MODEL ?? "claude-sonnet-5";

const response = await client.messages.create({
  model: MODEL,
  max_tokens: 256,
  messages: [{ role: "user", content: "What is a neural network in one sentence?" }],
});

console.log(response.content[0].text);
```

Raw HTTP no SDK
```python
import os
import urllib.request
import json

url = "https://api.anthropic.com/v1/messages"
headers = {
    "Content-Type": "application/json",
    "x-api-key": os.environ["ANTHROPIC_API_KEY"],
    "anthropic-version": "2023-06-01",
}
body = json.dumps({
    "model": os.environ.get("LLM_MODEL", "claude-sonnet-5"),
    "max_tokens": 256,
    "messages": [{"role": "user", "content": "What is a neural network in one sentence?"}],
}).encode()

req = urllib.request.Request(url, data=body, headers=headers, method="POST")
with urllib.request.urlopen(req) as resp:
    result = json.loads(resp.read())
    print(result["content"][0]["text"])
```
