# 🐬 DolphinVision Node

**Description:**

The **DolphinVision** node allows you to generate text descriptions of images using the [DolphinVision 7b](https://huggingface.co/cognitivecomputations/dolphin-2_6-phi-2) multimodal model (hosted on Hugging Face).

**Inputs:**

*   **`image` (IMAGE TENSOR)**: The input image tensor.
*   **`prompt` (STRING)**: The text prompt to guide the image description.

**Outputs:**

*   **`text` (STRING)**: The generated text description of the image.

**Usage:**

1.  Add the "DolphinVision" node to your ComfyUI workflow.
2.  Connect an image-providing node (e.g., `Load Image`) to the `image` input.
3.  Connect a text prompt node (e.g., `Text Input`) to the `prompt` input.
4.  The node will generate a text description based on the image and prompt.

**Advanced Usage:**

Experiment with different prompts to influence the style and content of the generated descriptions. You can use prompts to focus on specific objects, ask questions about the image, or guide the model towards a particular narrative.

**Model Loading:**

The `DolphinVisionNode` loads the model in `bf16` mode by default:

*   **`load_model(cache=False)`**:  This function loads the DolphinVision 7b model in `bf16` mode.
    *   `cache`: Determines whether to use a cached version of the model (if available).
*   **`generate_answer(image, prompt, **kwargs)`:** This function takes the image and prompt as input and generates the text description using the loaded model.
*   **`IS_CHANGED(image, prompt, **kwargs)`:** This internal function helps optimize performance by checking if inputs have changed, potentially avoiding redundant computations.
*  **`unload()`:** This function unloads the model from memory.  It's good practice to use this when the node is no longer needed to free up resources.

**Implementation Details:**

The node utilizes the `transformers` library to load and interact with the DolphinVision 7b model. The model is automatically downloaded from Hugging Face the first time it is used.
