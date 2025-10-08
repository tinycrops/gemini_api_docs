## Gemini API — Structured Output Protocol

This guide summarizes how to configure and use structured outputs (schema‑constrained JSON) with the Gemini API. For the full reference, see the official documentation: [Structured output](https://ai.google.dev/gemini-api/docs/structured-output).

### What it is
- **Structured output**: Direct the model to return JSON that conforms to a schema you provide.
- **Why**: Reliable parsing, typed consumption in your app, and easier downstream automation.

### Core protocol
1. **Choose a model that supports structured output** (for example, `gemini-flash-latest`).
2. **Set the response MIME type** to JSON:
   - Python: `response_mime_type="application/json"`
   - JavaScript: `responseMimeType: "application/json"`
3. **Provide a response schema** that specifies the expected structure:
   - Python: `response_schema=...` (supports Python type hints and Pydantic models)
   - JavaScript: `responseSchema: {...}` (use `Type` helpers from `@google/genai`)
4. **Send your prompt** as usual; the model will return JSON per your schema.

### Minimal examples

Python (type‑driven schema with Pydantic):

```python
from google import genai
from pydantic import BaseModel

class Recipe(BaseModel):
    recipe_name: str
    ingredients: list[str]

client = genai.Client()
response = client.models.generate_content(
    model="gemini-flash-latest",
    contents="List a few popular cookie recipes, and include the amounts of ingredients.",
    config={
        "response_mime_type": "application/json",
        "response_schema": list[Recipe],
    },
)

# JSON string
print(response.text)

# Parsed objects (see limitations below)
recipes: list[Recipe] = response.parsed
```

JavaScript/TypeScript (`@google/genai` with `Type` helpers):

```javascript
import { GoogleGenAI, Type } from "@google/genai";

const ai = new GoogleGenAI({});

async function main() {
  const response = await ai.models.generateContent({
    model: "gemini-flash-latest",
    contents:
      "List a few popular cookie recipes, and include the amounts of ingredients.",
    config: {
      responseMimeType: "application/json",
      responseSchema: {
        type: Type.ARRAY,
        items: {
          type: Type.OBJECT,
          properties: {
            recipeName: { type: Type.STRING },
            ingredients: {
              type: Type.ARRAY,
              items: { type: Type.STRING },
            },
          },
          // Ensure stable key ordering in outputs
          propertyOrdering: ["recipeName", "ingredients"],
        },
      },
    },
  });

  console.log(response.text); // JSON string
}

main();
```

### Authoring schemas: key points
- **Fields are optional by default**. If certain fields must be present, mark them as required in your schema (exact mechanism depends on the language helper you use).
- **Property ordering**: By default, properties are ordered alphabetically. If you need a specific order, specify `propertyOrdering` in the schema (JS example above).
- **Keep schemas concise**: The schema itself counts toward your input token budget.

### Output handling
- **Text vs parsed**:
  - `response.text`: JSON string (always available when you set `application/json`).
  - `response.parsed` (Python): Attempts to instantiate typed objects from the JSON.
- **Pydantic validators**: Not yet enforced by the API; if a `pydantic.ValidationError` occurs, it is suppressed and `response.parsed` may be empty or null. Always defensively handle missing fields.

### Complexity limits and errors
- Overly complex schemas can trigger `InvalidArgument: 400`. Complexity can come from:
  - Long property or enum names
  - Deeply nested arrays
  - Many optional properties
  - Extensive constraints (large enums, wide numeric ranges, complex formats)

Mitigations:
- Shorten property and enum names
- Flatten deeply nested structures
- Reduce the number of optional properties
- Limit enum sizes and heavy constraints

### Prompting tips
- If outputs are incomplete or off‑shape, add clarifying context to your prompt (examples, units, ranges).
- First inspect the model’s unconstrained output to see its natural structure, then adapt your schema accordingly.

### When to use structured output vs function calling
- **Structured output**: You already know the target JSON shape and want the model to fill it.
- **Function calling/tools**: You need the model to decide when/which external function to call, potentially multiple steps.

### Notes and best practices
- Validate and sanitize model JSON before executing any side effects.
- Prefer simple, flat schemas for reliability and performance.
- Include brief field descriptions in your schema (where supported) to steer the model.

### References
- Official docs: [Structured output](https://ai.google.dev/gemini-api/docs/structured-output)

