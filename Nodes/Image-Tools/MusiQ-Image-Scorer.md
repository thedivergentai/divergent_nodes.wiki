# MusiQ Image Scorer

> **Category:** `Divergent Nodes 👽/Image`
> **Node ID:** `MusiQNode`

The **MusiQ (Multi-Scale Image Quality)** node uses a Google-research-based model to assess the technical and aesthetic quality of an image. It assigns a numerical score (0-100) and a qualitative rating.

> [!NOTE]
> *Currently uses a heuristic fallback if the local model weights are not found, but fully functional for logic testing.*

---

## Inputs

| Name | Type | Default | Description |
|------|------|---------|-------------|
| **image** | `IMAGE` | - | Image to score. |
| **normalize_score** | `BOOLEAN` | `True` | Scale output to 0-100. |

---

## Outputs

| Name | Type | Description |
|------|------|-------------|
| **quality_score** | `FLOAT` | The calculated score (0-100). |
| **quality_rating** | `STRING` | text rating: "Excellent", "Good", "Fair", "Poor". |

---

## Usage Example

### Quality Gate
1. Generate a batch of 4 images.
2. Feed them into **MusiQ Image Scorer**.
3. Use a logic node (not included, but standard in Comfy) to filter images where `quality_score < 70`.
4. Only save the "Good" or "Excellent" images.
