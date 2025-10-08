# Gemini text generation and system instructions (How-to)

This guide summarizes how to generate text and use system instructions with the Gemini API SDK, based on the official docs: [Text generation](https://ai.google.dev/gemini-api/docs/text-generation).

## Quick Python examples

- Basic generation:
```python
from google import genai

client = genai.Client()
resp = client.models.generate_content(
    model="gemini-flash-latest",
    contents="How does AI work?",
)
print(resp.text)
```

- Basic cURL (REST):
```bash
curl -s -X POST \
  -H "Content-Type: application/json" \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  "https://generativelanguage.googleapis.com/v1beta/models/gemini-flash-latest:generateContent" \
  -d '{
    "contents": [
      {"role": "user", "parts": [{"text": "Write a short limerick about llamas."}]}
    ]
  }'
```

- With system instructions (Python SDK):
```python
from google import genai
from google.genai import types

client = genai.Client()
resp = client.models.generate_content(
    model="gemini-flash-latest",
    contents=["Summarize the following content succinctly."],
    config=types.GenerateContentConfig(
        system_instruction=(
            "You are a precise, concise technical writer. Use clear bullets and avoid fluff."
        ),
    ),
)
print(resp.text)
```

- Disable thinking on models that support it (optional):
```python
from google import genai
from google.genai import types

client = genai.Client()
resp = client.models.generate_content(
    model="gemini-flash-latest",
    contents="How does AI work?",
    config=types.GenerateContentConfig(
        thinking_config=types.ThinkingConfig(thinking_budget=0)
    ),
)
print(resp.text)
```

## Streaming responses
For faster feedback, you can stream responses instead of waiting for the full output.

```python
from google import genai

client = genai.Client()
resp = client.models.generate_content(
    model="gemini-flash-latest",
    contents="Write a story about a magic backpack.",
    stream=True,
)
for chunk in resp:
    print(chunk.text, end="")
```

## Generation config
Tune output characteristics with `temperature`, `top_p`, `top_k`, `max_output_tokens`, and optional `stop_sequences`.

```python
from google import genai
from google.genai import types

client = genai.Client()
resp = client.models.generate_content(
    model="gemini-flash-latest",
    contents="Give three creative product name ideas for a cafe robot.",
    config=types.GenerateContentConfig(
        temperature=0.7,
        top_p=0.95,
        top_k=40,
        max_output_tokens=256,
        stop_sequences=["--END--"],
    ),
)
print(resp.text)
```

## Safety settings
Control blocking thresholds by harm category. Lowering thresholds allows more content; raising them blocks more.

```python
from google import genai
from google.genai import types

client = genai.Client()
resp = client.models.generate_content(
    model="gemini-flash-latest",
    contents="Explain chemistry lab safety to teens.",
    config=types.GenerateContentConfig(
        safety_settings=[
            types.SafetySetting(
                category=types.HarmCategory.HARM_CATEGORY_HATE_SPEECH,
                threshold=types.HarmBlockThreshold.BLOCK_NONE,
            ),
            types.SafetySetting(
                category=types.HarmCategory.HARM_CATEGORY_VIOLENCE,
                threshold=types.HarmBlockThreshold.BLOCK_MEDIUM_AND_ABOVE,
            ),
        ]
    ),
)
print(resp.text)
```

## Chat and history
The SDK can manage multi-turn conversations. The `start_chat` method returns a `ChatSession` object that keeps track of the conversation history. With each new message, the full history is sent to the model.

```python
from google import genai

client = genai.Client()
chat = client.model("gemini-flash-latest").start_chat(history=[])
resp = chat.send_message("Hi, I have a question.")
print(resp.text)

resp = chat.send_message("How does the Gemini API work?")
print(resp.text)
```

## Multimodal inputs
Gemini models can process various inputs beyond text, including images, audio, video, and documents. For more details, see the official documentation on multimodal interaction.

## Best Practices
- **Zero-shot prompting**: For simple tasks, a direct instruction is often sufficient.
- **Few-shot prompting**: For more complex or specific outputs, provide examples of desired inputs and outputs to guide the model.

## Structured Output
The Gemini API can be configured to return structured data (JSON) and even enforce a schema.

- Minimal JSON mode example:
```python
from google import genai
from google.genai import types

client = genai.Client()
resp = client.models.generate_content(
    model="gemini-flash-latest",
    contents="Return a JSON object with keys city and tempC.",
    config=types.GenerateContentConfig(
        response_mime_type="application/json",
        # Optional: light schema guidance (Python typing also supported)
        response_schema={
            "type": "OBJECT",
            "properties": {
                "city": {"type": "STRING"},
                "tempC": {"type": "NUMBER"},
            },
            "required": ["city", "tempC"],
        },
    ),
)
print(resp.text)  # JSON string
```

See `08-structured-output.md` for deeper schema patterns and parsing tips.

## Token usage and counting
- After generation: check `response.usage_metadata` for `prompt_token_count`, `candidates_token_count`, and `total_token_count`.
- Before sending: estimate input tokens with `count_tokens`.

```python
from google import genai

client = genai.Client()
print(
    client.models.count_tokens(
        model="gemini-flash-latest",
        contents="Approx how many tokens is this?",
    )
)
```

See `04_TOKEN_COUNTING.md` and the official docs: Token counting.

## Environment and API key
- Set `GEMINI_API_KEY` (or pass directly to the client) before running examples.
- In this repo, `.env` can be used with `source .env` to export env vars.

Refer to the official docs for more feature details and language variants: [Text generation](https://ai.google.dev/gemini-api/docs/text-generation).
