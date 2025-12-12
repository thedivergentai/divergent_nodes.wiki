# Save Image Enhanced

> **Category:** `Divergent Nodes 👽/Image`  
> **Node ID:** `SaveImageEnhancedNode`  
> **Display Name:** `Save Image Enhanced (DN)`

The **Save Image Enhanced** node is a robust replacement for the standard ComfyUI save node. It offers organized file management with custom folder support, smart date-based naming, and the ability to save text captions alongside your images—perfect for LoRA training data preparation.

---

## Inputs

| Name | Type | Default | Rq? | Description |
|------|------|---------|-----|-------------|
| **images** | `IMAGE` | - | Yes | The image batch to save (supports batches). |
| **output_folder** | `STRING` | `output` | Yes | Subdirectory inside your ComfyUI output folder. Auto-creates if missing. |
| **filename_prefix** | `STRING` | `ComfyUI_DN_%date:yyyy-MM-dd%` | Yes | Supports date patterns like `%date:yyyy-MM-dd%`. |
| **add_counter_suffix**| `BOOLEAN` | `True` | Yes | Adds `_00001`, `_00002`, etc. to filenames to prevent overwriting. |
| **caption** | `STRING` | `""` | No | Optional text to save as a companion `.txt` file. (Lazy evaluation) |
| **caption_file_extension**| `STRING`| `.txt` | No | Extension for the caption file (e.g., `.txt`, `.caption`). |

---

## Outputs

| Name | Type | Description |
|------|------|-------------|
| **saved_paths** | `STRING` | Textual summary of saved file paths. |

---

## Usage Examples

### 1. Basic Organized Saving
```
output_folder: renders/my_project
filename_prefix: character_v1_%date:yyyy-MM-dd%
add_counter_suffix: True
```
**Result:**  
`ComfyUI/output/renders/my_project/character_v1_2025-12-13_00001.png`

### 2. LoRA Training Data Preparation
**Workflow:**
1. Generate an image with KSampler.
2. Use **[Divergent Gemini Node](../Gemini/Divergent-Gemini-Node)** with vision to describe the image.
3. Connect the image to `images`.
4. Connect the Gemini text output to `caption`.
5. Set `output_folder` to `training_data/my_concept`.
6. Set `caption_file_extension` to `.txt`.
7. Run.

**Result:**  
You now have matching files:
- `character_00001.png`
- `character_00001.txt` (with the generated caption)

Perfect for tools like Kohya or EveryDream trainers.

### 3. Date-Based Organization
Use dynamic prefixes to auto-organize by date:
```
filename_prefix: renders_%date:yyyy-MM%/image_%date:dd%
```
**Result:**  
`renders_2025-12/image_13_00001.png`

---

## Troubleshooting

### ❌ Error: "Permission denied"
**Solution:** Make sure the `output_folder` path is writable. On Windows, avoid system-protected directories.

### ⚠️ Caption file not saving
**Solution:** Verify:
1. `caption` input has content (not empty string).
2. `caption_file_extension` starts with a dot (`.txt`, not `txt`).

---

## Notes & Tips

> [!TIP]
> **Date Formatting:** You can use standard date format strings in the prefix:
> - `%date:yyyy-MM-dd%` → `2025-12-13`
> - `%date:HH-mm-ss%` → `14-30-45`
> - `%date:yyyy%` → `2025`

> [!TIP]
> **Batch Processing:** This node automatically handles image batches. If you pass 10 images, it saves 10 files with sequential counters.

> [!NOTE]
> **UTF-8 Safety:** All captions are automatically sanitized for UTF-8 encoding, preventing errors with special characters.
