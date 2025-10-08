## Files API: Work with media files in Gemini

Gemini models are multimodal and can understand text, images, audio, and video. The Files API lets you upload media and reference it in prompts, which is ideal for large inputs and reusing assets across multiple requests. Official guide: https://ai.google.dev/gemini-api/docs/files

### When to use the Files API
- Large inputs: If your request (files + text + instructions) is big, upload files and reference them instead of sending raw bytes each time.
- Reuse across calls: Uploaded files remain available for 48 hours and can be reused during that window.
- Compatibility: Works with images, audio, video, and common document types (for example, PDF). Provide an accurate MIME type.

### Quickstart (Python)
```python
from google import genai
from google.genai import types

client = genai.Client()

# 1) Upload a local file (audio/video/image/document)
myfile = client.files.upload(
    file="path/to/sample.mp4",
    mime_type="video/mp4",
    display_name="sample video",
)

# 2) Wait until the file is ACTIVE before using it
def wait_for_active(name: str, timeout_s: float = 60.0):
    import time
    end = time.time() + timeout_s
    while time.time() < end:
        f = client.files.get(name=name)
        if f.state == "ACTIVE":
            return f
        if f.state == "FAILED":
            msg = getattr(f.error, "message", None) or getattr(f.error, "details", None) or "unknown error"
            raise RuntimeError(f"File processing failed: {msg}")
        time.sleep(1.0)
    raise TimeoutError(f"Timed out waiting for file {name} to become ACTIVE")

active_file = wait_for_active(myfile.name)

# 3) Use the uploaded file in a generation call
resp = client.models.generate_content(
    model="gemini-flash-latest",
    contents=[
        types.Part.from_uri(active_file.uri, active_file.mime_type),
        "Summarize this video",
    ],
)
print(resp.text)
```

### Quickstart (JavaScript)
```javascript
import { GoogleAI, createUserContent, createPartFromUri } from "@google/genai";

const ai = new GoogleAI({});

async function waitForActive(ai, name, timeoutMs = 60000) {
  const start = Date.now();
  while (Date.now() - start < timeoutMs) {
    const f = await ai.files.get({ name });
    if (f.state === "ACTIVE") return f;
    if (f.state === "FAILED") {
      const msg = f.error?.message || f.error?.details || "unknown error";
      throw new Error(`File processing failed: ${msg}`);
    }
    await new Promise(r => setTimeout(r, 1000));
  }
  throw new Error(`Timed out waiting for file ${name} to become ACTIVE`);
}

async function main() {
  const myfile = await ai.files.upload({
    file: "path/to/sample.mp3",
    config: { mimeType: "audio/mpeg", displayName: "sample audio" },
  });

  const active = await waitForActive(ai, myfile.name);

  const response = await ai.models.generateContent({
    model: "gemini-flash-latest",
    contents: createUserContent([
      createPartFromUri(active.uri, active.mimeType),
      "Describe this audio clip",
    ]),
  });
  console.log(response.text);
}

main();
```

### Quickstart (REST)
1) Start a resumable upload, upload bytes, then reference the returned `file.uri` in a generation call.

Start upload session:
```bash
curl -s -X POST \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  -H "X-Goog-Upload-Protocol: resumable" \
  -H "X-Goog-Upload-Command: start" \
  -H "X-Goog-Upload-Header-Content-Type: video/mp4" \
  -H "Content-Type: application/json; charset=utf-8" \
  "https://generativelanguage.googleapis.com/v1beta/files:upload" \
  -d '{"file": {"displayName": "sample video"}}' \
  -D /tmp/upload_headers.txt
```

Upload bytes to the returned `X-Goog-Upload-URL`:
```bash
UPLOAD_URL=$(grep -i "X-Goog-Upload-URL" /tmp/upload_headers.txt | awk '{print $2}' | tr -d '\r')
curl -s -X POST \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  -H "X-Goog-Upload-Offset: 0" \
  -H "X-Goog-Upload-Command: upload, finalize" \
  -H "Content-Type: application/octet-stream" \
  --data-binary @path/to/sample.mp4 \
  "$UPLOAD_URL"
```

Then use `file.uri` in `generateContent` as a `fileData`/URI part. See the official guide for complete cURL variants: https://ai.google.dev/gemini-api/docs/files

### Get file metadata
```python
myfile = client.files.upload(file="path/to/sample.mp3", mime_type="audio/mpeg")
fetched = client.files.get(name=myfile.name)
print(fetched.uri, fetched.state)
```

### List uploaded files
```python
for f in client.files.list():
    print(f.name, f.state)
```

### Delete a file
```python
myfile = client.files.upload(file="path/to/sample.mp3", mime_type="audio/mpeg")
client.files.delete(name=myfile.name)
```

### Download a generated file
Some model outputs return a `file_data` part that points to a downloadable asset. You can fetch it via the file’s `download_uri`.

```python
import requests
f = client.files.get(name="files/abc123")
if getattr(f, "download_uri", None):
    data = requests.get(f.download_uri, timeout=30).content
    open("output.bin", "wb").write(data)
```

### Usage limits and behavior
- Storage window: Files are stored for 48 hours.
- Capacity: Up to 20 GB total per project; up to 2 GB per file.
- Downloadability: Uploaded files are not directly downloadable. Generated files (that include a `download_uri`) can be downloaded.
- Privacy: File URIs are project-scoped and not publicly accessible.
- Cost: Files API is available at no cost where Gemini API is available. See the official guide for the latest details: https://ai.google.dev/gemini-api/docs/files

### Troubleshooting
- **“The File <id> is not in an ACTIVE state and usage is not allowed.”**
  - Upload processing can take a short time. Poll `files.get(name=...)` until `state == ACTIVE` before using the file in `generate_content`.
- **Upload errors or missing `file` metadata**
  - Check your API key and network. Ensure a valid MIME type is provided for local uploads. See examples and guidance in the official docs: [Files API docs](https://ai.google.dev/gemini-api/docs/files).

### Best practices
- Include a correct `mime_type` when uploading to improve processing accuracy.
- Reuse the same uploaded file across prompts within 48 hours to avoid re-uploading.
- Be explicit in your prompt about how to use the media (for example, “Summarize this video” or “Transcribe this audio”).
- Handle states: treat `PROCESSING` as transient; handle `FAILED` with a surfaced error; don’t assume immediate availability.

### What’s next
- Explore more multimodal examples and prompt strategies in the Gemini documentation.
- Learn about token counting, structured output, and long-context features.
- Read the full guide: [Files API docs](https://ai.google.dev/gemini-api/docs/files).
