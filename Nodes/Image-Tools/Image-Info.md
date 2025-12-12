# Image Info

> **Category:** `Divergent Nodes 👽/Image`
> **Node ID:** `ImageInfo`

A utility node that breaks down an image tensor into its raw components. Essential for logic-based workflows where you need to know if an image is landscape, portrait, or what its exact dimensions are.

---

## Inputs

| Name | Type | Default | Description |
|------|------|---------|-------------|
| **image** | `IMAGE` | - | The image to analyze. |

---

## Outputs

| Name | Type | Description |
|------|------|-------------|
| **width** | `INT` | Image width in pixels. |
| **height** | `INT` | Image height in pixels. |
| **batch_size** | `INT` | Number of images in the batch. |
| **channels** | `INT` | Color channels (usually 3 for RGB). |
| **aspect_ratio** | `FLOAT` | Width divided by Height (e.g., 1.77 for 16:9). |
| **is_landscape** | `BOOLEAN`| `True` if Width > Height. |

---

## Usage Example

### Conditional Resizing
1. Connect image to **Image Info**.
2. Connect `is_landscape` to a logic switch.
3. If True -> Resize to 1280x720.
4. If False -> Resize to 720x1280.
