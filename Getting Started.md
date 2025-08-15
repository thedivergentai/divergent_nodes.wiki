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

3.  **Set up API Key (for Gemini Node):**
    *   **Recommended:** Create or update `config.json` in the `divergent_nodes` directory (this directory) with your Google AI Studio API key:
        ```json
        {
          "GOOGLE_API_KEY": "YOUR_API_KEY_HERE"
        }
        ```
    *   **Alternatively (less preferred):** Create a file named `.env` in the `divergent_nodes` directory (this directory).
    *   Add your Google AI Studio API key to the `.env` file in the following format:
        ```
        GOOGLE_API_KEY=YOUR_API_KEY_HERE
        ```
    *   Refer to the `example_config.json` or `.env.example` file for guidance.
    *   The `config.json` and `.env` files are included in `.gitignore` and will not be tracked by Git.

4.  **Restart ComfyUI:**

    To ensure ComfyUI recognizes and loads the newly installed Divergent Nodes, restart the ComfyUI application.

## Basic Usage

This section provides basic examples of how to use each node. For more detailed information and advanced usage, refer to the [Nodes](Nodes) page.

### Divergent CLIP Token Counter

This node counts the number of CLIP tokens in a given text string.

1.  Add the "CLIP Token Counter" node to your workflow.
2.  Connect a text source (e.g., a text input node) to the `text` input.
3.  The node will output the `token_count` (an integer).

## Core Concepts

*   **CLIP Token Counting:** CLIP (Contrastive Language-Image Pre-training) models use a tokenizer to convert text into numerical tokens. Understanding token counts is important when working with text prompts, as CLIP models have a limited context window (typically 77 tokens).
*   **Multimodal Generation:** This refers to the process of generating text from multiple input modalities, such as images and text prompts.
