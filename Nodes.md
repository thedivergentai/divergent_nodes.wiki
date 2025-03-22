# Nodes

This section provides detailed documentation for each of the Divergent Nodes.

## Divergent CLIP Token Counter

**Description:** Accurately count CLIP tokens in a text string. Essential for workflows with token limits.

**Inputs:**

*   `text` (STRING, Multiline): The text to count tokens from.

**Outputs:**

*   `token_count` (INT): The number of CLIP tokens in the text.

**Key Features:** Zero token handling, robust text processing, CLIP standard compliance.

## UTF8 Encoder

**Description:** Ensures text is encoded in UTF-8 format to prevent workflow errors caused by incorrect character encoding.

**Inputs:**

*   `text` (STRING): The text to encode in UTF-8.

**Outputs:**

*   `text` (STRING): The UTF-8 encoded text.

**Key Features:** Handles potential decoding issues, ensures consistent text encoding.

## Data Store

**Description:** Stores any input data locally within a specified directory, using a memory stack system.

**Inputs:**

*   `data` (*): Any type of data to be stored.
*   `directory` (STRING): The directory to store the data in. Defaults to "store" in the repository root.
*   `memory_stack_size` (INT): The number of memory stacks to use. Minimum is 1.

**Outputs:**

*   None

**Key Features:** Stores any data type, uses a memory stack system, and saves data to text files.

## Gemma Multimodal Ollama

**Description:** Integrates the Gemma model via Ollama for multimodal tasks, allowing you to process images and prompts.

**Inputs:**

*   `ollama_base_url` (STRING): Base URL of the Ollama server (default: http://localhost:11434).
*   `model_name` (STRING): Name of the Gemma model in Ollama (default: gemma-3-27b-it-abliterated-IQ2_S.gguf).
*   `mmproj_file_url` (STRING): URL for the mmproj file (default: https://huggingface.co/bartowski/mlabonne_gemma-3-27b-it-abliterated-GGUF/blob/main/mmproj-mlabonne_gemma-3-27b-it-abliterated-f32.gguf).
*   `image` (IMAGE): ComfyUI Image object.
*   `prompt` (STRING): Text prompt.

**Outputs:**

*   `response` (STRING): The generated text response from Gemma.

**Key Features:** Multimodal processing with Gemma and Ollama, image and text input, easy integration.
