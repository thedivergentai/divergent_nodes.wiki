# Divergent Gemini Node

> **Category:** `Divergent Nodes 👽/Gemini`  
> **Node ID:** `DivergentGeminiNode`  
> **Display Name:** `Divergent Gemini Node`

The **Divergent Gemini Node** is your gateway to Google's powerful Gemini models within ComfyUI. It supports text-to-text generation, vision capabilities (multimodal), and advanced "thinking" features for complex reasoning.

Unlike standard API nodes, this node includes built-in retry logic, safety setting controls, and "Lazy" image evaluation to save resources.

---

## Inputs

| Name | Type | Default | Range | Rq? | Description |
|------|------|---------|-------|-----|-------------|
| **model** | `COMBO` | `gemini-1.5-flash` | *See Models* | Yes | Select the Gemini model. Supports Pro, Flash, and 2.0+ experimental builds. |
| **prompt** | `STRING` | *"Describe..."* | - | Yes | The main text instructions for the model. Multiline supported. |
| **temperature** | `FLOAT` | `0.9` | `0.0 - 2.0` | Yes | Controls creativity. Higher = more creative/random. Lower = more deterministic. |
| **top_p** | `FLOAT` | `1.0` | `0.0 - 1.0` | Yes | Nucleus sampling probability threshold. |
| **top_k** | `INT` | `1` | `1 - 100` | Yes | Top-K sampling threshold. |
| **max_output_tokens** | `INT` | `2048` | `1 - 8192` | Yes | Maximum length of the generated response. |
| **safety_harassment** | `COMBO` | *Block Med+* | - | Yes | Safety filter for harassment content. |
| **safety_hate_speech** | `COMBO` | *Block Med+* | - | Yes | Safety filter for hate speech. |
| **safety_sexually_explicit** | `COMBO` | *Block Med+* | - | Yes | Safety filter for sexual content. |
| **safety_dangerous_content** | `COMBO` | *Block Med+* | - | Yes | Safety filter for dangerous content. |
| **image_optional** | `IMAGE` | `None` | - | No | Connect an image here to use Gemini's vision capabilities. (Lazy evaluation) |
| **api_key_override** | `STRING` | `""` | - | No | Overrides the global API key for this specific node. |
| **max_retries** | `INT` | `3` | `0 - 10` | No | Maximum retry attempts on API failures. |
| **retry_delay_seconds** | `INT` | `5` | `1 - 60` | No | Delay between retry attempts (in seconds). |
| **extended_thinking** | `BOOLEAN` | `True` | - | No | Enables "thinking" process for supported models (like 2.0 Flash Thinking). |
| **thinking_token_budget**| `INT` | `-1` | `-1 - 8192` | No | Token limit for thinking process. `-1` lets the model decide. |
| **output_thoughts** | `BOOLEAN` | `False` | - | No | If true, includes the internal thought process in the final text output. |

### Available Models
- `gemini-1.5-pro`
- `gemini-1.5-flash`
- `gemini-1.5-flash-8b`
- `gemini-2.0-flash`
- `gemini-2.0-flash-lite`
- `gemini-2.5-pro`
- `gemini-2.5-flash`
- `gemini-2.5-flash-lite`

---

## Outputs

| Name | Type | Description |
|------|------|-------------|
| **text** | `STRING` | The generated response from the Gemini model. |

---

## Usage Examples

### 1. Basic Text Generation
Connect a **String Primitive** to `prompt` with:
```
Write a short story about a robot learning to paint.
```
Connect the output `text` to a **Preview Text** node to see the result.

### 2. Vision (Image Captioning)
1. Load an image using **Load Image**.
2. Connect the image to `image_optional`.
3. Set `prompt` to: `"Describe this image in detail, focusing on colors, composition, and mood."`
4. The model will analyze the image and generate a description.

### 3. Advanced Reasoning (Thinking Models)
1. Select a thinking-capable model: `gemini-2.0-flash-thinking` or `gemini-2.5-pro`.
2. Enable `extended_thinking`.
3. Ask a complex question:
```
Solve this logic puzzle: If all Bloops are Razzies and all Razzies are Lazzies, are all Bloops definitely Lazzies?
```
4. Set `output_thoughts` to `True` to see the model's reasoning process.

### 4. Batch Captioning Workflow
For multiple images, use **[Gemini Batch Process](Gemini-Batch-Process)** instead.

---

## Troubleshooting

### ❌ Error: "API key not found"
**Solution:** Set your `GOOGLE_API_KEY` in `config.json` or use `api_key_override`.

### ❌ Error: "429 Too Many Requests"
**Solution:** You've hit the free tier rate limit. Either:
- Increase `retry_delay_seconds` to 10-15 seconds.
- Reduce request frequency.
- Upgrade to a paid API plan.

### ⚠️ Warning: Image not loading
**Solution:** Make sure the image tensor is in the correct format `[B, H, W, C]`. Use **[Image Info](../Image-Tools/Image-Info)** to verify.

### ⚠️ Response is cut off
**Solution:** Increase `max_output_tokens` (max: 8192 for most models).

---

## Notes & Tips

> [!TIP]
> **Thinking Models:** For complex tasks (coding, math, logic), use models that support "thinking" (like 2.0/2.5 models). These models internally reason before responding, resulting in significantly higher quality outputs.

> [!TIP]
> **Temperature Guide:**
> - `0.0 - 0.3`: Deterministic, factual (good for captions, translations)
> - `0.7 - 1.0`: Creative, varied (good for stories, brainstorming)
> - `1.5 - 2.0`: Highly random (experimental, chaotic)

> [!WARNING]
> **API Quotas:** The Free tier of Gemini API has rate limits. Monitor your usage at [Google AI Studio](https://aistudio.google.com/).

> [!NOTE]
> **Lazy Evaluation:** The `image_optional` input uses lazy evaluation, meaning the image is only processed if it's connected. This saves memory when you're only doing text generation.
