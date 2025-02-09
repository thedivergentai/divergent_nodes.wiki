# Getting Started with Divergent Nodes

This guide will help you install and start using Divergent Nodes in your ComfyUI setup.

## Installation

1.  **Clone the Repository:**

    Open your ComfyUI `custom_nodes` directory and clone the Divergent Nodes repository:

    ```bash
    git clone https://github.com/thedivergentai/divergent_nodes.git custom_nodes/divergent_nodes
    ```

    Alternatively, you can download the repository as a ZIP file and extract its contents into the `custom_nodes` directory.

2.  **Install Dependencies:**

    Navigate into the `divergent_nodes` directory within `custom_nodes` and install the required Python packages using pip:

    ```bash
    pip install -r requirements.txt
    ```

3.  **Restart ComfyUI:**

    To ensure ComfyUI recognizes and loads the newly installed Divergent Nodes, restart the ComfyUI application.

## Basic Usage

This section provides basic examples of how to use each node. For more detailed information and advanced usage, refer to the [Nodes](Nodes) page.

### Divergent CLIP Token Counter

This node counts the number of CLIP tokens in a given text string.

1.  Add the "Divergent CLIP Token Counter" node to your workflow.
2.  Connect a text source (e.g., a text input node) to the `text` input.
3.  The node will output the `token_count` (an integer).

### 🐬 DolphinVision Node

This node generates text descriptions of images using the DolphinVision 7b model.

1.  Add the "DolphinVision" node to your workflow.
2.  Connect an image source (e.g., a "Load Image" node) to the `image` input.
3.  Connect a text prompt to the `prompt` input.
4.  The node will output a `text` description of the image.

## Core Concepts

*   **CLIP Token Counting:** CLIP (Contrastive Language-Image Pre-training) models use a tokenizer to convert text into numerical tokens. Understanding token counts is important when working with text prompts, as CLIP models have a limited context window (typically 77 tokens).
*   **Multimodal Generation:** This refers to the process of generating text from multiple input modalities, such as images and text prompts. The DolphinVision node performs multimodal generation by combining information from the input image and prompt to create a descriptive text.
