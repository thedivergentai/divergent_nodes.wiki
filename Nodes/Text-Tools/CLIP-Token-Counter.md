# CLIP Token Counter

> **Category:** `Divergent Nodes 👽/Text Utils`  
> **Node ID:** `CLIPTokenCounter`  
> **Display Name:** `CLIP Token Counter`

Don't let your prompts get truncated. The **CLIP Token Counter** analyzes your text against the CLIP tokenizer (used by Stable Diffusion) and tells you exactly how many tokens it consumes.

This is *essential* for optimizing prompts for Stable Diffusion 1.5 (77 token limit) and SDXL (77 per text encoder, up to 225 total).

---

## Inputs

| Name | Type | Default | Rq? | Description |
|------|------|---------|-----|-------------|
| **clip** | `CLIP` | - | Yes | The CLIP model loaded from your checkpoint. |
| **text** | `STRING` | `""` | Yes | The prompt text to analyze (multiline supported). |
| **show_breakdown** | `BOOLEAN` | `False` | No | If True, logs a per-word token breakdown to the console. |

---

## Outputs

| Name | Type | Description |
|------|------|-------------|
| **token_count** | `INT` | The total number of tokens consumed. |
| **analysis** | `STRING` | A detailed text report (e.g., "75/77 tokens used. Remaining: 2"). |

---

## Usage Examples

### 1. Real-Time Prompt Optimization
**Workflow:**
1. Load your checkpoint → Connect **CLIP** output.
2. Create a **String Primitive** for your positive prompt.
3. Connect the string to:
   - Your **CLIP Text Encode (Prompt)** node.
   - This **CLIP Token Counter** node.
4. Connect `analysis` to **[Preview Text](Preview-Text)**.
5. As you type in the prompt, watch the preview update in real-time.

### 2. Debugging "Why is my prompt not working?"
If your prompt is:
```
A beautiful landscape with mountains, rivers, forests, clouds, sunset, golden hour lighting, dramatic sky, photorealistic, 8k, highly detailed, masterpiece, trending on artstation, award winning
```

The token counter might show:
```
Token count: 89
Max tokens (CLIP): 77
⚠️ WARNING: Exceeds CLIP limit by 12 tokens!
```

**What this means:** Your model is silently truncating the last 12 tokens. The words after "photorealistic" are being ignored.

### 3. Word Breakdown (Debugging)
Enable `show_breakdown` to see which words are "expensive":

Console output:
```
Word breakdown (10+ words):
  'photorealistic': 3 tokens
  'masterpiece': 2 tokens
  'trending': 1 token
  'artstation': 2 tokens
```

This helps you identify multi-token words that you might want to simplify.

---

## Understanding Token Limits

| Model | Token Limit | Notes |
|-------|-------------|-------|
| **SD 1.5** | 77 | Hard limit. Excess is truncated. |
| **SDXL** | 77 per encoder (225 total) | Two text encoders. More flexible. |

> [!WARNING]
> **Truncation is Silent:** ComfyUI and Stable Diffusion will NOT warn you if your prompt exceeds the token limit. They simply cut it off. Use this node to avoid surprises.

---

## Troubleshooting

### ❌ Error: "CLIP object has no attribute 'tokenizer'"
**Solution:** Make sure you're passing the actual CLIP model output from a **Load Checkpoint** node, not a string or conditioning.

### ❌ Token count seems wrong
**Solution:** Different CLIP versions tokenize differently. Make sure the CLIP model matches your checkpoint (SD1.5 vs SDXL).

---

## Notes & Tips

> [!TIP]
> **Optimization Strategy:** If you're over the limit:
> 1. Remove filler words: "and", "the", "a".
> 2. Replace multi-token words: "photorealistic" → "photo".
> 3. Use weighted syntax: `(important concept:1.2)` instead of repeating words.

> [!TIP]
> **Use with [Prompt Combiner](Prompt-Combiner):** Build prompts modularly, then count the final combined result to ensure it fits.

> [!NOTE]
> **Caching:** The tokenizer is cached internally for performance. Repeated counts on the same CLIP model are nearly instant.
