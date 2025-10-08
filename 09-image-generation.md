# Gemini image generation (How-to)

This guide summarizes how to generate images with the Gemini API, based on the official docs: https://ai.google.dev/gemini-api/docs/image-generation

Notes
- Use a model that supports image generation (for example, a recent Flash model). Check the official docs for supported models in your region.
- Responses return image bytes as base64-encoded data in an inline part; you must decode and write to a file (PNG/JPEG).
- Costs, rate limits, and safety policies apply. See provider docs for details.

## Quick Python example (PNG)
```python
import os, base64
from google import genai
from google.genai import types

# Configure auth via env var GEMINI_API_KEY
client = genai.Client()

prompt = (
    "Generate a high-quality watercolor illustration of a red fox "
    "in a misty forest, cinematic lighting, soft bokeh."
)

resp = client.models.generate_content(
    model="gemini-flash-latest",
    contents=prompt,
    # Ask the model to return an image
    config=types.GenerateContentConfig(
        response_mime_type="image/png",
    ),
)

# Extract base64 image data and write to a file
part = resp.candidates[0].content.parts[0]
image_b64 = part.inline_data.data  # base64-encoded PNG
with open("generated.png", "wb") as f:
    f.write(base64.b64decode(image_b64))
print("Wrote generated.png")
```

## Basic cURL (REST)
The REST shape mirrors the SDK. You send a text prompt and request an image MIME type. The response includes inline base64 image data you can decode and save.

```bash
curl -s -X POST \
  -H "Content-Type: application/json" \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  "https://generativelanguage.googleapis.com/v1beta/models/gemini-flash-latest:generateContent" \
  -d '{
    "contents": [
      {"role": "user", "parts": [{"text": "Create a watercolor illustration of a red fox."}]}
    ],
    "generationConfig": {
      "responseMimeType": "image/png"
    }
  }'
```

Then decode the `inlineData.data` field from the first candidate into a file, for example with `jq` and a small script in your language of choice.

## Tips and options
- Prompting: Be explicit about style, medium, mood, lighting, camera, and composition.
- MIME type: Use `response_mime_type` as `image/png` or `image/jpeg` depending on needs.
- Safety: You can provide `safety_settings` in `GenerateContentConfig` (Python) or `safetySettings` (REST) to tune threshold behavior.
- Determinism: Image generation is inherently stochastic; experiment with `temperature` if exposed for your model.
- Multiple attempts: You can call generate multiple times to explore variations; store results with meaningful names.

## Image-to-image (conceptual)
To guide generation with an example image, include it along with your text prompt as an input part. You can inline small images (base64) or reference uploaded files via the Files API.

Python (inline image bytes as an input part):
```python
import base64
from google import genai
from google.genai import types

client = genai.Client()
image_bytes = open("input.png", "rb").read()

resp = client.models.generate_content(
    model="gemini-flash-latest",
    contents=[
        types.Part.from_bytes(image_bytes, mime_type="image/png"),
        "Restyle this as a watercolor landscape poster, vivid yet soft.",
    ],
    config=types.GenerateContentConfig(response_mime_type="image/png"),
)
img_b64 = resp.candidates[0].content.parts[0].inline_data.data
open("restyled.png", "wb").write(base64.b64decode(img_b64))
```

For larger or reusable media, see `07-files-api.md` for uploading and referencing files.

## Troubleshooting
- Text returned instead of an image: Ensure you set `response_mime_type`/`responseMimeType` to an image type and your chosen model supports image generation.
- Safety block: Check `resp.candidates[0].safety_ratings` (SDK) or `promptFeedback/safetyRatings` (REST). Adjust prompt or safety settings.
- Empty candidates: Reduce prompt complexity, try a different model version, or retry with a fresh request.
- Unsupported model: Switch to a model that lists image generation support in the official docs.

## References
- Official guide: https://ai.google.dev/gemini-api/docs/image-generation
- Text generation overview: `03-GEMINI_TEXT_GEN_HOWTO.md`
- Files API for media inputs: `07-files-api.md`
- Structured output patterns (for JSON, not images): `08-structured-output.md`

