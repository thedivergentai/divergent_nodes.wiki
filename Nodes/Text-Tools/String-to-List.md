# String to List

> **Category:** `Divergent Nodes 👽/Text Utils`  
> **Node ID:** `StringToList`  
> **Display Name:** `String to List`

Turns a multiline block of text into a list of individual strings. This is the primary way to create batches of prompts for the **[Gemini Batch Process](../Gemini/Gemini-Batch-Process)** node or for iterating over concepts.

---

## Inputs

| Name | Type | Default | Rq? | Description |
|------|------|---------|-----|-------------|
| **text** | `STRING` | `""` | Yes | The input text block (multiline supported). |
| **delimiter** | `STRING` | `\n` | Yes | What separates the items? Default is newline. Supports `\n`, `\t`, `,`, etc. |
| **strip_whitespace**| `BOOLEAN` | `True` | Yes | Removes spaces/tabs from start and end of each item. |
| **remove_empty** | `BOOLEAN` | `True` | Yes | Ignores empty lines/items. |

---

## Outputs

| Name | Type | Description |
|------|------|-------------|
| **strings** | `STRING` (List) | A list object containing the split text items. |

---

## Usage Examples

### 1. Batch Prompts (Newline Delimited)
**Input:**
```
A cat sitting on a windowsill
A dog playing in a park
A bird flying over mountains
```

**Settings:**
- `delimiter`: `\n` (newline)
- `remove_empty`: `True`

**Output:** List of 3 strings.

### 2. CSV-Style (Comma Delimited)
**Input:**
```
red, blue, green, yellow
```

**Settings:**
- `delimiter`: `,`
- `strip_whitespace`: `True`

**Output:** `["red", "blue", "green", "yellow"]`

### 3. Tab-Separated Values
Use `\t` as delimiter for TSV files.

### 4. Workflow: Batch Captions from File
1. Load a `.txt` file containing 50 prompts (one per line).
2. Paste content into a **String Primitive**.
3. Connect to **String to List**.
4. Connect output to **[Gemini Batch Process](../Gemini/Gemini-Batch-Process)** `prompts` input.

---

## Delimiter Reference

| Delimiter | Description | Example |
|-----------|-------------|---------|
| `\n` | Newline (default) | Splits by line breaks |
| `,` | Comma | CSV-style splitting |
| `\t` | Tab | TSV/spreadsheet data |
| `;` | Semicolon | Alternative separator |
| `\|` | Pipe | Custom delimiter |

> [!NOTE]
> The backslash escape sequences (`\n`, `\t`) are automatically converted to their actual characters.

---

## Troubleshooting

### ❌ Output is empty list
**Solution:** Check your `delimiter`. If you're using `,` but your text has newlines, it won't split correctly.

### ⚠️ Extra empty items in list
**Solution:** Enable `remove_empty` to automatically filter out blank lines.

---

## Notes & Tips

> [!TIP]
> **Use Cases:**
> - Creating batch prompts for **Gemini Batch Process**
> - Loading lists of LoRA names for **[XY Plot](../Utils/LoRA-Strength-XY-Plot)**
> - Splitting positive/negative prompt fragments for **[Prompt Combiner](Prompt-Combiner)**

> [!TIP]
> **Preserve Formatting:** If you need to keep exact spacing/newlines, set `strip_whitespace` to `False`.
