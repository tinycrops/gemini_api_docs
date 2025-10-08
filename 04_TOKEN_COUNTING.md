# Gemini API token counting (quick reference)

Source: [Gemini API docs — Understand and count tokens](https://ai.google.dev/gemini-api/docs/tokens?lang=python)

- **What is a token**: ~4 characters on average; 100 tokens ≈ 60–80 English words.
- **Context window**: Each model has input/output token limits. See the model info for `input_token_limit` and `output_token_limit`.
- **Where to get counts**:
  - Before sending input: call `count_tokens` with your contents to get input-only tokens.
  - After a response: inspect `response.usage_metadata` for `prompt_token_count`, `candidates_token_count`, `total_token_count`, and for thinking models `thoughts_token_count`. With context caching, see `cached_content_token_count`.
- **Multimodal costs**:
  - Images: 258 tokens if both dimensions ≤384 px. Larger images are tiled into 768×768 px tiles; each tile counts as 258 tokens.
  - Video: 263 tokens/second.
  - Audio: 32 tokens/second.
- **System instructions/tools**: Count towards the input token total.

## YouTube Video Token Counting

YouTube videos can be processed through the Gemini API by providing the video URL as file data. The token calculation for YouTube videos follows the same principles as uploaded video files:

- **Video frames**: Sampled at 1 frame per second (FPS)
  - Default media resolution: 258 tokens per frame
  - Low media resolution: 66 tokens per frame
- **Audio**: 32 tokens per second
- **Metadata**: Additional tokens for video metadata
- **Total**: ~300 tokens/second at default resolution, ~100 tokens/second at low resolution

**Key considerations for YouTube videos:**
- Only public YouTube videos are supported (not private or unlisted)
- Videos are processed with the same sampling rates as uploaded files (1 FPS, 1Kbps audio)
- Token counts include both video frames and audio content
- You can use `videoMetadata` to specify time ranges for token calculation

**Python example for YouTube video token counting:**

```python
from google import genai
from google.genai import types

client = genai.Client()

# Count tokens for a full YouTube video
youtube_content = types.Content(
    parts=[
        types.Part(
            file_data=types.FileData(file_uri='https://www.youtube.com/watch?v=9hE5-98ZeCg')
        ),
        types.Part(text='Analyze this video content.')
    ]
)
token_count = client.models.count_tokens(model="gemini-2.5-flash", contents=youtube_content)
print(f"Total tokens for YouTube video: {token_count}")

# Count tokens for a specific time range (clipped video)
clipped_content = types.Content(
    parts=[
        types.Part(
            file_data=types.FileData(
                file_uri='https://www.youtube.com/watch?v=XEzRZ35urlk',
                video_metadata=types.VideoMetadata(
                    start_offset='1250s',  # Start at 20:50
                    end_offset='1570s'     # End at 26:10
                )
            )
        ),
        types.Part(text='Summarize this video segment.')
    ]
)
clipped_token_count = client.models.count_tokens(model="gemini-2.5-flash", contents=clipped_content)
print(f"Tokens for clipped video segment: {clipped_token_count}")
```

## Minimal Python examples

```python
from google import genai
from google.genai import types

client = genai.Client()

# Get model limits
info = client.models.get(model="gemini-2.5-flash")
print(info.input_token_limit, info.output_token_limit)

# Count tokens for text-only input
print(client.models.count_tokens(model="gemini-2.5-flash", contents="hello world"))

# Count tokens for chat history
history = [
    types.Content(role="user", parts=[types.Part(text="Hi my name is Bob")]),
    types.Content(role="model", parts=[types.Part(text="Hi Bob!")]),
]
print(client.models.count_tokens(model="gemini-2.5-flash", contents=history))

# Count tokens for text + uploaded file
img = client.files.upload(file="organ.jpg")
print(client.models.count_tokens(model="gemini-2.5-flash", contents=["Tell me about this", img]))

# Count tokens for YouTube video content
youtube_content = types.Content(
    parts=[
        types.Part(
            file_data=types.FileData(file_uri='https://www.youtube.com/watch?v=9hE5-98ZeCg')
        ),
        types.Part(text='Please summarize this video.')
    ]
)
print(client.models.count_tokens(model="gemini-2.5-flash", contents=youtube_content))
```

- For end-to-end examples and Colab, see the official docs: [Gemini API token counting](https://ai.google.dev/gemini-api/docs/tokens?lang=python).

> Figures and examples summarized from the official documentation. Please refer to the upstream page for updates and exact semantics.
