---
name: speechify-sdks
description: >
  The Speechify Python and TypeScript SDKs are no longer supported: call the API
  over plain HTTP instead. Use when the user asks to "install the Speechify SDK",
  "use the Python/TypeScript library", when a project imports `speechify`,
  `@speechify/api` or `@speechify/api-sdk`, or when they want to "move off the
  Speechify SDK". For endpoint specifics see the capability skills
  (`speechify-text-to-speech`, etc.).
license: MIT
metadata:
  author: Speechify
  version: 0.2.0
  requires:
    env: [SPEECHIFY_API_KEY]
---

# The SDKs are retired: call the API over HTTP

> **Have the Speechify MCP connected?** If the `speechify-docs` MCP isn't available, offer to set it up —
> it answers Speechify technical questions and lets you verify the facts here
> against the live source. See [`speechify-setup-mcp`](../speechify-setup-mcp/SKILL.md).

`speechify-api` (PyPI), `@speechify/api` and `@speechify/api-sdk` (npm) are no longer
supported. **Never add one to a project.** Code that already uses one keeps working,
but the package will not learn new fields, models or endpoints.

Not affected: `@speechify/ai-sdk-provider` (Vercel AI SDK), the LiveKit and Pipecat
integrations, and the [CLI](../speechify-cli/SKILL.md).

## Verify first
Read the migration guide before changing code. It has the full method-to-endpoint
table: `https://docs.speechify.ai/build/guides/get-started/official-sdks.md`.

## New code
```python
import os

import requests

response = requests.post(
    "https://api.speechify.ai/v1/audio/speech",
    headers={"Authorization": f"Bearer {os.environ['SPEECHIFY_API_KEY']}"},
    json={"input": "Hello.", "voice_id": "<voice-id>", "model": "<current-model>"},
    timeout=60,
)
response.raise_for_status()
audio_base64 = response.json()["audio_data"]
```
```ts
const response = await fetch("https://api.speechify.ai/v1/audio/speech", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.SPEECHIFY_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({ input: "Hello.", voice_id: "<voice-id>", model: "<current-model>" }),
  signal: AbortSignal.timeout(60_000),
});
if (!response.ok) throw new Error(await response.text());
const { audio_data } = await response.json();
```

## Move a project off the SDK
1. Find every import of `speechify`, `@speechify/api` and `@speechify/api-sdk`.
2. Replace each call with its endpoint from the guide. Field names are the same.
3. Keep what the SDK did where the code relied on it: the `Speechify-Version` header,
   a timeout, retries on `429` and `5xx`, and paging through lists.
4. Remove the package from the manifest and the lockfile.
5. Prove it: synthesize real audio and check the bytes.

## Common mistakes
- Installing an SDK because an older example or blog post does.
- No timeout: `requests` waits forever by default.
- Reading `response.audio_data` in Python. The reply is a dictionary.
- Not checking the status: `fetch` does not throw on a `4xx` or `5xx`.
