# Prompt Combiner

> **Category:** `Divergent Nodes 👽/Text Utils`
> **Node ID:** `PromptCombiner`

A simple but essential utility for modular prompting. It takes a list of strings (or individual strings converted to list) and joins them into a single prompt with a custom separator.

---

## Inputs

| Name | Type | Default | Description |
|------|------|---------|-------------|
| **prompts** | `STRING` | - | A list of string inputs. |
| **separator** | `STRING` | `, ` | The character(s) used to join them. |

---

## Outputs

| Name | Type | Description |
|------|------|-------------|
| **combined_prompt** | `STRING` | The final concatenated string. |

---

## Usage Example

### Modular Styles
1. Have one text node for "Subject" (e.g., "A cat").
2. Have another text node for "Style" (e.g., "Cyberpunk, neon lights").
3. Use **Prompt Combiner** with separator `, `.
4. Result: "A cat, Cyberpunk, neon lights".
