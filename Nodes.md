# Nodes

This section provides detailed documentation for each of the Divergent Nodes.

## CLIP Token Counter

**Description:** Accurately count CLIP tokens in a text string. Essential for workflows with token limits.

**Inputs:**

*   `text` (STRING, Multiline): The text to count tokens from.
*   `tokenizer_name` (COMBO): The name of the Hugging Face CLIP tokenizer model to use (e.g., `openai/clip-vit-base-patch32`, `stabilityai/stable-diffusion-clip-vit-large-patch14`).

**Outputs:**

*   `token_count` (INT): The number of CLIP tokens in the text.

**Category:** `Divergent AI 👽/Text Utils`

## Divergent Gemini Node

**Description:** Connects to the Google Gemini API to generate text based on a prompt and optional image input.

**Inputs:**

*   `model` (COMBO): Select the Gemini model to use (list dynamically fetched if API key is valid).
*   `prompt` (STRING): The text prompt for generation.
*   `image_optional` (IMAGE): Optional image input for multimodal models (e.g., gemini-pro-vision, gemini-1.5-*).
*   `temperature` (FLOAT): Controls randomness. Higher values (e.g., 1.0) are more creative, lower values (e.g., 0.2) are more deterministic. (0.0-2.0)
*   `top_p` (FLOAT): Nucleus sampling probability threshold (e.g., 0.95). 1.0 disables. (0.0-1.0)
*   `top_k` (INT): Top-K sampling threshold (consider probability of token). (>= 1)
*   `max_output_tokens` (INT): Maximum number of tokens to generate in the response. (>= 1)
*   `safety_harassment` / `safety_hate_speech` / `safety_sexually_explicit` / `safety_dangerous_content` (COMBO): Safety thresholds for different safety categories.
*   `extended_thinking` (BOOLEAN, default: `True`): If `True`, the model may use extended thinking (internal reasoning) if supported. When `False`, thinking mode is explicitly disabled by sending `include_thoughts=False` to the API.
*   `thinking_token_budget` (INT, default: `-1`): Token budget for the model's thinking process.
    *   `-1`: Automatic (model determines budget). In this mode, the API manages the thought token allocation. The `max_output_tokens` parameter will be applied as a total limit for *both* the generated response and thoughts. It is possible for thoughts to consume a significant portion, or even all, of this budget, potentially resulting in a `MAX_TOKENS` error with no generated text if the response cannot fit.
    *   `0`: Disables thinking (equivalent to `extended_thinking: False`).
    *   `>0`: Sets a specific token budget for thoughts.
    *   **Important:** If `extended_thinking` is `True` and `thinking_token_budget` is `>0`, the node will automatically reduce the `max_output_tokens` provided to the API by this budget. This ensures the generated response adheres to the remaining token limit, effectively reserving tokens for thoughts. For example, if `max_output_tokens` is 2048 and `thinking_token_budget` is 500, the effective `max_output_tokens` for the *response* will be 1548.
*   `cached_context` (STRING, default: `""`): Optional: The text context to cache. If provided, this context will be cached and reused for subsequent requests. The cache name is automatically generated from a hash of the context.

**Outputs:**

*   `text` (STRING): The generated text response from the Gemini API, or an error/status message.
*   `prompt_tokens` (INT): The number of tokens in the input prompt.
*   `response_tokens` (INT): The number of tokens in the generated response.
*   `thoughts_tokens` (INT): The number of tokens used by the model for internal reasoning (if `extended_thinking` is enabled and supported).

**Category:** `Divergent AI 👽/Gemini`

## KoboldCpp API Connector (Basic)

**Description:** Connects to an **already running** KoboldCpp instance via its API for text generation. Does **not** launch or manage the process.

**Inputs:**

*   `api_url` (STRING): Base URL of the running KoboldCpp API (e.g., `http://localhost:5001`).
*   `prompt` (STRING): Text prompt.
*   `max_length` / `temperature` / `top_p` / `top_k` / `rep_pen`: Generation parameters.
*   `image_optional` (IMAGE): Optional image input (requires compatible model/mmproj loaded on the running instance).
*   `stop_sequence` (STRING): Optional comma/newline separated stop sequences.

**Outputs:**

*   `text` (STRING): Generated text or error message.

**Category:** `Divergent AI 👽/KoboldCpp`

## LoRA Strength XY Plot

**Description:** Generates an image grid comparing different LoRAs (X-axis) against varying model strengths (Y-axis).

**Inputs:**

*   `checkpoint_name` (COMBO): Base model checkpoint.
*   `lora_folder_path` (STRING): Path to folder containing LoRA files.
*   `positive` / `negative` (CONDITIONING): Text conditioning.
*   `latent_image` (LATENT): Initial latent image.
*   `seed` / `steps` / `cfg` / `sampler_name` / `scheduler`: Sampling parameters.
*   `x_lora_steps` (INT): Number of LoRAs for X-axis (0=all).
*   `y_strength_steps` (INT): Number of strength steps for Y-axis.
*   `max_strength` (FLOAT): Maximum LoRA strength for Y-axis.
*   `opt_clip` / `opt_vae` (CLIP/VAE): Optional CLIP/VAE overrides.
*   `save_individual_images` (BOOLEAN): Save each grid cell image.
*   `output_folder_name` (STRING): Subfolder name for saved images.
*   `row_gap` / `col_gap` (INT): Gaps in the final grid.
*   `draw_labels` (BOOLEAN): Draw labels on the grid.
*   `x_axis_label` / `y_axis_label` (STRING): Optional overall axis labels.

**Outputs:**

*   `xy_plot_image` (IMAGE): The final generated XY plot grid image.

**Category:** `Divergent AI 👽/XY Plots`

## MusiQ Image Scorer

**Description:** Scores images based on aesthetic and technical quality using Google's MusiQ models. It allows you to select which type of scoring to perform (aesthetic, technical, or both) and which specific technical model to use.

**Inputs:**

*   `image` (IMAGE): The image to be scored.
*   `aesthetic_model` (COMBO): The aesthetic model to use (currently only `AVA`).
*   `technical_model` (COMBO): The technical model to use (`KonIQ-10k`, `SPAQ`, `PaQ-2-PiQ`).
*   `score_aesthetic` (BOOLEAN): Enable/disable aesthetic scoring.
*   `score_technical` (BOOLEAN): Enable/disable technical scoring.

**Outputs:**

*   `AESTHETIC_SCORE` (FLOAT): The aesthetic quality score (0.0 if disabled or error).
*   `TECHNICAL_SCORE` (FLOAT): The technical quality score (0.0 if disabled or error).
*   `ERROR_MESSAGE` (STRING): Any error or warning messages during scoring.

**Category:** `Divergent AI 👽/MusiQ`

## Save Image Enhanced (DN)

**Description:** Saves the input images to a specified directory with optional caption and filename counter. Provides enhanced options compared to the standard Save Image node, including custom output folder and flexible filename prefixing.

**Inputs:**

*   `images` (IMAGE): The images to save.
*   `filename_prefix` (STRING, default: `"ComfyUI_DN_%date:yyyy-MM-dd%"`): The prefix for the file to save. This may include formatting information such as `%date:yyyy-MM-dd%` or `%Empty Latent Image.width%` to include values from nodes. Supports `%batch_num%`.
*   `output_folder` (STRING, default: `"output"`): The folder to save the images to. Can be relative to ComfyUI's output or an absolute path.
*   `add_counter_suffix` (BOOLEAN, default: `True`): If `True`, adds an incrementing numerical suffix (`_00001_`) to the filename to prevent overwriting.
*   `caption_file_extension` (STRING, default: `".txt"`): The extension for the caption file. (Optional)
*   `caption` (STRING): String to save as a caption file. (Optional, Force Input)

**Outputs:**

*   `last_filename_saved` (STRING): The full path of the last image file saved.

**Category:** `Divergent AI 👽/Image`
