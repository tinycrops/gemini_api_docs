# Gemini speech generation (How-to)

This guide summarizes how to generate speech (audio) with the Gemini API, based on the official docs: https://ai.google.dev/gemini-api/docs/speech-generation

Notes
- Use a model that supports speech/audio output (for example, a recent Flash model). Check the official docs for supported models in your region.
- Responses return audio bytes as base64-encoded data in an inline part; you must decode and write to a file.
- Choose an audio `response_mime_type` your app can handle (for example, `audio/wav`, `audio/mp3`, or `audio/ogg; codecs=opus`). See the provider docs for the latest supported formats.
- Costs, rate limits, and safety policies apply. See provider docs for details.

## Quick Python example (text → audio file)
```python
import os, base64
from google import genai
from google.genai import types

# Configure auth via env var GEMINI_API_KEY
client = genai.Client()

prompt = (
    "Read the following message in a natural, clear voice: "
    "Welcome to our app! Here are today’s updates."
)

resp = client.models.generate_content(
    model="gemini-flash-latest",
    contents=prompt,
    # Ask the model to return audio
    config=types.GenerateContentConfig(
        response_mime_type="audio/wav",  # or audio/mp3, audio/ogg; codecs=opus
    ),
)

# Extract base64 audio data and write to a file
part = resp.candidates[0].content.parts[0]
audio_b64 = part.inline_data.data  # base64-encoded audio
with open("speech.wav", "wb") as f:
    f.write(base64.b64decode(audio_b64))
print("Wrote speech.wav")
```

## Basic cURL (REST)
The REST shape mirrors the SDK. You send a text prompt and request an audio MIME type. The response includes inline base64 audio you can decode and save.

```bash
curl -s -X POST \
  -H "Content-Type: application/json" \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  "https://generativelanguage.googleapis.com/v1beta/models/gemini-flash-latest:generateContent" \
  -d '{
    "contents": [
      {"role": "user", "parts": [{"text": "Read this in a clear, friendly voice: Welcome to our app!"}]}
    ],
    "generationConfig": {
      "responseMimeType": "audio/wav"
    }
  }'
```

Then decode the `inlineData.data` field from the first candidate into a file using your preferred language tooling.

## Tips and options
- Prompting: State tone, pace, and emphasis in the text (e.g., “friendly, steady pace, light emphasis on key words”).
- MIME type: Use `response_mime_type`/`responseMimeType` to select formats your playback stack supports.
- Length and pauses: You can include punctuation and explicit cues like “(short pause)” to encourage pacing.
- Safety: Provide `safety_settings` (`GenerateContentConfig` in SDK or `safetySettings` in REST) to tune thresholds as needed.
- Determinism: Voice output may vary slightly across runs; adjust `temperature` if exposed for your chosen model.

## From generated text to speech
You can first have the model draft text, then request audio by calling generate again with the finalized script and an audio `response_mime_type`.

Python (two-step flow):
```python
from google import genai
from google.genai import types
import base64

client = genai.Client()

# Step 1: Draft the script
draft = client.models.generate_content(
    model="gemini-pro",
    contents="Write a 20-second welcome message for first-time users.",
)
script_text = draft.text

# Step 2: Convert to audio
audio_resp = client.models.generate_content(
    model="gemini-flash-latest",
    contents=script_text,
    config=types.GenerateContentConfig(response_mime_type="audio/mp3"),
)
audio_b64 = audio_resp.candidates[0].content.parts[0].inline_data.data
open("welcome.mp3", "wb").write(base64.b64decode(audio_b64))
```

## Troubleshooting
- Text returned instead of audio: Ensure you set `response_mime_type`/`responseMimeType` to an audio type and that the model supports audio output.
- Safety block: Inspect safety ratings (`resp.candidates[0].safety_ratings` in SDK or `promptFeedback/safetyRatings` in REST). Adjust content or safety settings.
- Empty candidates: Simplify the prompt, try a different model version, or retry.
- Playback issues: Verify the chosen container/codec is supported by your player and that you decoded base64 correctly.

## References
- Official guide: https://ai.google.dev/gemini-api/docs/speech-generation
- Text generation overview: `03-GEMINI_TEXT_GEN_HOWTO.md`
- Structured output patterns: `08-structured-output.md`

