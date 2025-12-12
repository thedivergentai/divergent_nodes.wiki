# LoRA Strength XY Plot

> **Category:** `Divergent Nodes 👽/Utils`
> **Node ID:** `LoraStrengthXYPlot`

Visualizing how a LoRA affects your generation at different strengths is crucial for fine-tuning. This node generates the configuration data needed to build an XY Plot (grid) of multiple LoRAs against a range of strength values.

---

## Inputs

| Name | Type | Default | Rq? | Description |
|------|------|---------|-----|-------------|
| **lora_names** | `STRING` | - | Yes | List of LoRA filenames (one per line). |
| **strength_values** | `STRING` | `0.0, 0.5, 1.0` | Yes | Comma-separated strength values to test. |
| **grid_columns** | `INT` | `3` | Yes | How many columns wide should the resulting grid be? |
| **annotate_images** | `BOOLEAN` | `True` | No | If True, writes the LoRA name and strength on the image. |

---

## Outputs

| Name | Type | Description |
|------|------|-------------|
| **plot_data** | `STRING` | The structured configuration string for the plotter. |
| **total_combinations**| `INT` | Total number of images that will be generated. |

---

## Usage Example

### Comparison Grid
1. Enter 3 LoRA names in `lora_names`.
2. Enter `0.5, 0.8, 1.0` in `strength_values`.
3. Connect `plot_data` to a compatible **XY Plot** runner (or custom script node that accepts this format).
4. Run. The output will be a grid of 9 images (3 LoRAs × 3 Strengths).
