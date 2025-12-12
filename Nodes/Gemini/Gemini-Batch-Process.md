# Gemini Batch Process

> **Category:** `Divergent Nodes 👽/Gemini`  
> **Node ID:** `GeminiBatchProcess`  
> **Display Name:** `Gemini Batch Process`

The **Gemini Batch Process** node allows you to run prompts against a list of inputs efficiently. It is designed to work with list types (e.g., list of strings, list of images) and process them sequentially, returning lists of results and errors.

This is perfect for bulk captioning, bulk translation, or analyzing video frames.

---

## Inputs

| Name | Type | Default | Rq? | Description |
|------|------|---------|-----|-------------|
| **model** | `COMBO` | `gemini-1.5-flash` | Yes | The Gemini model to use for the batch. |
| **prompts** | `STRING` (List) | - | Yes | A **List** of prompts. Use **[String to List](../Text-Tools/String-to-List)** to create. |
| **temperature** | `FLOAT` | `0.9` | Yes | Creativity control (0.0 = deterministic, 2.0 = chaotic). |
| **max_output_tokens** | `INT` | `2048` | Yes | Max tokens per individual response. |
| **safety_harassment** | `COMBO` | *Block Med+* | Yes | Safety filter for harassment. |
| **safety_hate_speech** | `COMBO` | *Block Med+* | Yes | Safety filter for hate speech. |
| **safety_sexually_explicit** | `COMBO` | *Block Med+* | Yes | Safety filter for sexual content. |
| **safety_dangerous_content** | `COMBO` | *Block Med+* | Yes | Safety filter for dangerous content. |
| **images** | `IMAGE` (List) | `None` | No | Optional **List** of images. Length should match prompts. |
| **api_key_override** | `STRING` | `""` | No | Specific API key for this batch. |
| **max_retries** | `INT` | `3` | No | Retry attempts per request. |

---

## Outputs

| Name | Type | Description |
|------|------|-------------|
| **texts** | `STRING` (List) | A list of generated text responses (one per prompt). |
| **errors** | `STRING` (List) | A list of error messages. Empty string `""` if successful. |

---

## Usage Examples

### 1. Bulk Image Captioning
**Workflow:**
1. Load a batch of images → `[10, H, W, C]`.
2. Use **[String to List](../Text-Tools/String-to-List)** to create 10 identical prompts:
   ```
   Describe this image in detail.
   Describe this image in detail.
   ...
   ```
   Or use one prompt and the node will broadcast it.
3. Connect images to `images`.
4. Connect prompts to `prompts`.
5. Output `texts` will contain a caption for each image.
6. Use **[Save Image Enhanced](../Image-Tools/Save-Image-Enhanced)** to save images with captions.

### 2. Multi-Prompt Batch (No Images)
Process a list of questions:
```
What is the capital of France?
Explain quantum computing in simple terms.
Write a haiku about coffee.
```
Use **String to List** with delimiter `\n`, then connect to `prompts`.

### 3. Mixed Batch (Some Images, Some Text Only)
- Prompt 1: "Describe this image." + Image 1
- Prompt 2: "What is 2+2?" + No image
- Prompt 3: "Analyze this photo." + Image 2

The node handles missing images gracefully (skips vision for that prompt).

---

## List Handling

> [!IMPORTANT]
> **Prompt/Image Length Matching:**
> - If `images` has **fewer** items than `prompts`, the node will **pad** with the last image repeated.
> - If `images` has **more** items than `prompts`, extra images are ignored.
> - **Best practice:** Ensure both lists are the same length.

---

## Troubleshooting

### ❌ Error: "Expected list, got string"
**Solution:** You need to pass a **list** of strings to `prompts`, not a single string. Use **[String to List](../Text-Tools/String-to-List)** to convert.

### ⚠️ Some images skipped
**Solution:** Check the `errors` output list. If a specific index has an error message, that request failed (e.g., API rate limit, bad image format).

### 🐌 Batch is very slow
**Solution:**
- Batch processing is **sequential**, not parallel (to avoid rate limits).
- For 100 images, expect ~2-3 minutes on free tier.
- Use a faster model like `gemini-2.0-flash-lite` or upgrade to paid tier.

---

## Notes & Tips

> [!TIP]
> **Use Cases:**
> - Dataset captioning for LoRA training
> - Video frame analysis (extract frames → batch process)
> - Bulk translation of text files
> - A/B testing multiple prompts on the same image

> [!WARNING]
> **Rate Limits:** Free tier has strict limits. Batch processing can hit these quickly. Monitor your usage at [Google AI Studio](https://aistudio.google.com/).

> [!NOTE]
> **Error Handling:** Unlike the single node, this node will NOT stop on the first error. It processes all prompts and returns partial results + error messages.
