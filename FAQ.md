# Frequently Asked Questions

Common questions and solutions for Divergent Nodes users.

---

## Installation & Setup

### Q: Where do I install Divergent Nodes?
**A:** In your `ComfyUI/custom_nodes/` directory. See the **[Getting Started](Getting-Started)** guide.

### Q: Do I need to restart ComfyUI after installation?
**A:** Yes, a full restart is required (stop the server, not just refresh the browser).

### Q: Can I use Divergent Nodes with portable ComfyUI?
**A:** Yes. Place it in `ComfyUI_windows_portable/ComfyUI/custom_nodes/divergent_nodes`.

---

## Gemini Nodes

### Q: Do I need a paid Google account?
**A:** No. The free tier of Google AI Studio provides a generous quota. [Get your free API key here](https://aistudio.google.com/app/apikey).

### Q: Which Gemini model should I use?
**A:**
- **For speed:** `gemini-2.0-flash-lite` or `gemini-1.5-flash-8b`
- **For quality:** `gemini-2.5-pro` or `gemini-1.5-pro`
- **ForReasoning:** `gemini-2.0-flash-thinking` or `gemini-2.5-pro`

### Q: What's the difference between thinking and non-thinking models?
**A:** Thinking models (2.0+) internally "reason" before responding, significantly improving accuracy for complex tasks like coding, math, and logic puzzles. Enable `extended_thinking` to use this feature.

### Q: Can I process multiple images at once?
**A:** Yes! Use **[Gemini Batch Process](Nodes/Gemini/Gemini-Batch-Process)** for bulk operations.

### Q: I'm getting rate limit errors (429).
**A:** 
1. Increase `retry_delay_seconds` to 10-15.
2. Reduce batch size.
3. Upgrade to a paid API plan.

---

## Image Tools

### Q: Can Save Image Enhanced save to a network drive?
**A:** Yes, use an absolute path like `Z:/shared/renders` in `output_folder`.

### Q: Does MusiQ require downloading model weights?
**A:** Currently, it uses a heuristic fallback. Full MusiQ model support is planned for a future update.

### Q: Why isn't Image Info showing batch size correctly?
**A:** Make sure you're passing an `IMAGE` tensor with shape `[B, H, W, C]`. Some nodes output single images as `[1, H, W, C]`.

---

## Text Tools

### Q: What's the CLIP token limit for SDXL?
**A:** SDXL uses two text encoders, each with 77 tokens, for a total capacity of ~225 tokens. However, the **[CLIP Token Counter](Nodes/Text-Tools/CLIP-Token-Counter)** shows the count for a single encoder.

### Q: Can I use Prompt Combiner with weighted syntax?
**A:** Yes. Example:
```
Input 1: "(masterpiece:1.3)"
Input 2: "beautiful landscape"
Separator: ", "
Output: "(masterpiece:1.3), beautiful landscape"
```

---

## Troubleshooting

### Q: My nodes aren't showing up in ComfyUI.
**A:** 
1. Verify installation path: `custom_nodes/divergent_nodes`.
2. Check console for Python errors.
3. Reinstall dependencies: `pip install -r requirements.txt --force-reinstall`.
4. Restart ComfyUI completely.

### Q: I see "ModuleNotFoundError: No module named 'google.genai'".
**A:** Run `pip install -r requirements.txt` in the `divergent_nodes` directory.

### Q: The logs are hard to read.
**A:** Divergent Nodes uses enhanced colored logging. If your terminal doesn't support colors, you can disable them in your ComfyUI settings (if available) or check your terminal emulator settings.

---

## Contributing

### Q: Can I submit new node ideas?
**A:** Absolutely! Open an **[Issue](https://github.com/thedivergentai/divergent_nodes/issues)** with the "Feature Request" label.

### Q: I found a bug. What should I do?
**A:** Open an issue with:
1. Node name
2. ComfyUI version
3. Error message (from console)
4. Steps to reproduce

### Q: Can I contribute code?
**A:** Yes! See the **[Contributing](Contributing)** guide for our v3 coding standards.

---

## Performance

### Q: Do these nodes slow down ComfyUI?
**A:** No. All nodes use lazy evaluation where possible, meaning they only execute when connected and triggered.

### Q: Is there a maximum batch size for Gemini Batch Process?
**A:** Technically no, but free tier rate limits make batches over 20-30 very slow. Paid tier handles hundreds easily.

---

*Have a question not listed here? [Open an issue](https://github.com/thedivergentai/divergent_nodes/issues) and we'll add it!*
