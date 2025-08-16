# 📚 Nodes Reference

This section provides detailed documentation for each of the custom nodes available in Divergent Nodes.

## 🔑 Logging Key

For a detailed explanation of the enhanced logging features, including color codes and emojis, please refer to the [Logging Key](Logging.md) page.

---

## 🤖 CLIP Token Counter

| | |
|---|---|
| ![CLIP Token Counter Node](assets/node_CLIP_Token_Counter.png) | **Description:** Accurately counts CLIP tokens in a given text string using a specified Hugging Face tokenizer. Essential for workflows with token limits and for precise prompt engineering. <br><br> **Category:** `Divergent AI 👽/Text Utils` |

### Inputs:
*   `text` (STRING, Multiline): The text string for which to count tokens.
*   `tokenizer_name` (COMBO): Select the Hugging Face CLIP tokenizer to use (e.g., `"openai/clip-vit-base-patch32"`, `"stabilityai/stable-diffusion-clip-vit-large-patch14"`).

### Outputs:
*   `token_count` (INT): The total number of tokens in the input text, including special tokens.

### Usage:
Provide a text string and select a CLIP tokenizer. The node will output the total token count. This is useful for understanding the length of prompts or other text inputs in terms of tokens, which can be relevant for models with token limits.

---

## ♊ Divergent Gemini Node

| | |
|---|---|
| ![Divergent Gemini Node](assets/node_Divergent_Gemini_Node.png) | **Description:** Connects to the Google Gemini API to generate text based on a prompt and optional image input. This node requires a `GOOGLE_API_KEY` to be set in your `config.json` or `.env` file. <br><br> **Category:** `Divergent AI 👽/Gemini` |

### Inputs:
*   `model` (COMBO): Select the Gemini model to use (e.g., `gemini-pro`, `gemini-pro-vision`, `gemini-1.5-flash-latest`). The list is dynamically fetched if your API key is valid.
*   `prompt` (STRING, Multiline): The text prompt for generation.
*   `image_optional` (IMAGE, Optional): Optional image input for multimodal models (e.g., `gemini-pro-vision`, `gemini-1.5-*`).
*   `temperature` (FLOAT, default: `0.9`, range: `0.0` to `2.0`): Controls randomness. Higher values (e.g., 1.0) are more creative, lower values (e.g., 0.2) are more deterministic.
*   `top_p` (FLOAT, default: `1.0`, range: `0.0` to `1.0`): Nucleus sampling probability threshold (e.g., 0.95). A value of 1.0 disables this setting.
*   `top_k` (INT, default: `1`, range: `1` to `100`): Top-K sampling threshold (considers the probability of the token).
*   `max_output_tokens` (INT, default: `2048`, range: `1` to `8192`): Maximum number of tokens to generate in the response.
*   `safety_harassment` / `safety_hate_speech` / `safety_sexually_explicit` / `safety_dangerous_content` (COMBO): Safety thresholds for different content categories. Options include `BLOCK_NONE`, `BLOCK_LOW_AND_ABOVE`, `BLOCK_MEDIUM_AND_ABOVE`, `BLOCK_HIGH_AND_ABOVE`.
*   `extended_thinking` (BOOLEAN, default: `True`): If `True`, the model may use extended thinking (internal reasoning) if supported by the selected model. When `False`, thinking mode is explicitly disabled by sending `include_thoughts=False` to the API.
*   `thinking_token_budget` (INT, default: `-1`): Token budget for the model's internal thinking process.
    *   `-1`: Automatic (model determines budget). In this mode, the API manages the thought token allocation. The `max_output_tokens` parameter will be applied as a total limit for *both* the generated response and thoughts. It is possible for thoughts to consume a significant portion, or even all, of this budget, potentially resulting in a `MAX_TOKENS` error with no generated text if the response cannot fit.
    *   `0`: Disables thinking (equivalent to `extended_thinking: False`).
    *   `>0`: Sets a specific token budget for thoughts.
    *   **Important:** If `extended_thinking` is `True` and `thinking_token_budget` is `>0`, the node will automatically reduce the `max_output_tokens` provided to the API by this budget. This ensures the generated response adheres to the remaining token limit, effectively reserving tokens for thoughts. For example, if `max_output_tokens` is 2048 and `thinking_token_budget` is 500, the effective `max_output_tokens` for the *response* will be 1548.
*   `output_thoughts` (BOOLEAN, default: `False`): If `True`, the model's internal thought process will be included in the output text. Otherwise, thoughts are suppressed from the output.

### Outputs:
*   `text` (STRING): The generated text response from the Gemini API, or an error/status message.

### Usage:
Connect a text prompt and optionally an image. Select the desired Gemini model and configure generation and safety settings. The node will output the generated text. Ensure your `GOOGLE_API_KEY` is set as an environment variable or in `config.json`.

---

## 💻 KoboldCpp API Connector (Basic)

| | |
|---|---|
| ![KoboldCpp API Connector Node](assets/node_KoboldCpp_API_Conector.png) | **Description:** Connects to an **already running** KoboldCpp instance via its API for text generation. This node does **not** launch or manage the KoboldCpp process itself. <br><br> **Category:** `Divergent AI 👽/KoboldCpp` |

### Inputs:
*   `api_url` (STRING, default: `http://127.0.0.1:5001`): The base URL of the running KoboldCpp API.
*   `prompt` (STRING, Multiline): The text prompt for generation.
*   `max_length` (INT, default: `512`, range: `1` to `16384`): Maximum number of tokens to generate.
*   `temperature` (FLOAT, default: `0.7`, range: `0.0` to `2.0`): Sampling temperature. Higher values lead to more random outputs.
*   `top_p` (FLOAT, default: `0.92`, range: `0.0` to `1.0`): Nucleus sampling probability.
*   `top_k` (INT, default: `0`, range: `0` to `1000`): Top-K sampling (0 disables).
*   `rep_pen` (FLOAT, default: `1.1`, range: `0.0` to `3.0`): Repetition penalty. Higher values discourage repetition.
*   `image_optional` (IMAGE, Optional): Optional image input for multimodal models (requires compatible model/mmproj loaded on the running instance).
*   `stop_sequence` (STRING, Optional, Multiline): Comma or newline-separated strings that will stop the generation when encountered.

### Outputs:
*   `text` (STRING): The generated text response from the KoboldCpp API, or an error message if the request fails.

### Usage:
Ensure your KoboldCpp instance is running and accessible at the specified `api_url`. Provide a `prompt` and configure the generation parameters. Optionally, connect an image for multimodal models or specify `stop_sequence` to control generation length.

---

## 📊 LoRA Strength XY Plot

| | |
|---|---|
| ![LoRA Strength XY Plot Node](assets/node_XY_Plot_Lora_Strength.png) | **Description:** Generates an image grid comparing different LoRA models (X-axis) against varying LoRA strengths (Y-axis). It uses provided Model, CLIP, and VAE inputs to generate images for each combination, then assembles them into a single grid. <br><br> **Category:** `Divergent AI 👽/XY Plots` |

### Inputs:
*   `model` (MODEL): The input base model.
*   `clip` (CLIP): The input CLIP model.
*   `vae` (VAE): The input VAE model.
*   `lora_folder_path` (STRING, default: `loras/`): Path to the folder containing LoRA files (can be relative to `ComfyUI/models/loras` or an absolute path).
*   `positive` (CONDITIONING): Positive conditioning for image generation.
*   `negative` (CONDITIONING): Negative conditioning for image generation.
*   `latent_image` (LATENT): The initial latent image for sampling.
*   `seed` (INT, default: `0`): The starting seed for image generation. Each subsequent image in the plot will use an incremented seed.
*   `steps` (INT, default: `20`, range: `1` to `10000`): Number of sampling steps.
*   `cfg` (FLOAT, default: `7.0`, range: `0.0` to `100.0`): Classifier Free Guidance scale.
*   `sampler_name` (COMBO): The sampler algorithm to use (e.g., `euler`, `dpmpp_2m`).
*   `scheduler` (COMBO): The scheduler to use with the sampler (e.g., `normal`, `karras`).
*   `x_lora_steps` (INT, default: `3`, range: `0` to `100`): Number of LoRAs to plot on the X-axis. `0` means all detected LoRAs, `1` means only the last detected LoRA.
*   `y_strength_steps` (INT, default: `3`, range: `1` to `100`): Number of strength steps to plot on the Y-axis.
*   `max_strength` (FLOAT, default: `1.0`, range: `0.0` to `5.0`): The maximum LoRA strength to test on the Y-axis. Strengths will be evenly distributed from 0.0 to this value.
*   `save_individual_images` (BOOLEAN, default: `False`): If `True`, saves each individual image generated for the grid to the output folder.
*   `display_last_image` (BOOLEAN, default: `False`): If `True`, outputs the last generated image as a separate preview.
*   `output_folder_name` (STRING, default: `XYPlot_LoRA-Strength`): The name of the subfolder within ComfyUI's output directory where the plot and individual images (if enabled) will be saved.
*   `row_gap` (INT, default: `10`, range: `0` to `200`): Pixel gap between rows in the assembled plot.
*   `col_gap` (INT, default: `10`, range: `0` to `200`): Pixel gap between columns in the assembled plot.
*   `draw_labels` (BOOLEAN, default: `True`): If `True`, draws labels for LoRA names and strengths on the plot.
*   `x_axis_label` (STRING, default: `LoRA`): Custom label for the X-axis.
*   `y_axis_label` (STRING, default: `Strength`): Custom label for the Y-axis.

### Outputs:
*   `xy_plot_image` (IMAGE): The assembled grid image of all generated variations.
*   `last_generated_image` (IMAGE): The last individual image generated during the plot process (useful for previewing).

### Usage:
Connect your base `MODEL`, `CLIP`, `VAE`, `positive` and `negative` conditionings, and a `latent_image`. Specify the `lora_folder_path` and configure the number of LoRAs and strength steps for the plot. The node will generate a grid of images, allowing you to visually compare the effects of different LoRAs at various strengths.

---

## 🎶 MusiQ Image Scorer

| | |
|---|---|
| ![MusiQ Image Scorer Node](assets/node_MusiQ_Image_Scorer.png) | **Description:** Scores images based on aesthetic and technical quality using Google's MusiQ models. It allows you to select which type of scoring to perform (aesthetic, technical, or both) and which specific technical model to use. <br><br> **Category:** `Divergent AI 👽/MusiQ` |

### Inputs:
*   `image` (IMAGE): The image to be scored.
*   `score_aesthetic` (BOOLEAN, default: `True`): Whether to calculate and return the aesthetic score.
*   `score_technical` (BOOLEAN, default: `True`): Whether to calculate and return the technical score.
*   `model_path` (STRING, Optional): Path to a custom MusiQ model. Leave empty to use the default downloaded model.

### Outputs:
*   `AESTHETIC_SCORE` (FLOAT): The aesthetic quality score of the image (0.0 - 10.0).
*   `TECHNICAL_SCORE` (FLOAT): The technical quality score of the image (0.0 - 100.0).
*   `FINAL_AVERAGE_SCORE_OUT_OF_10` (INT): The rounded average of aesthetic and technical scores, scaled to 0-10.
*   `FINAL_AVERAGE_SCORE_OUT_OF_100` (INT): The rounded average of aesthetic and technical scores, scaled to 0-100.
*   `ERROR_MESSAGE` (STRING): Any error messages encountered during processing.

### Usage:
Connect an image to the `image` input. You can choose to score aesthetic, technical, or both. The node will output the individual scores and a combined average score in two different scales.

---

## 💾 Save Image Enhanced (DN)

| | |
|---|---|
| ![Save Image Enhanced (DN) Node](assets/node_Save_Image_Enhanced_DN.png) | **Description:** Saves the input images to a specified directory with enhanced options compared to the standard Save Image node. This includes custom filename prefixes, optional caption saving, and an incrementing counter suffix. <br><br> **Category:** `Divergent AI 👽/Image` |

### Inputs:
*   `images` (IMAGE): The images to save.
*   `filename_prefix` (STRING, default: `"ComfyUI_DN_%date:yyyy-MM-dd%"`): The prefix for the saved file. This supports formatting information such as `%date:yyyy-MM-dd%` (for current date), `%Empty Latent Image.width%` (to include values from other nodes), and `%batch_num%` (for the current image's batch number).
*   `output_folder` (STRING, default: `"output"`): The folder to save the images to. This can be a path relative to ComfyUI's output directory or an absolute path.
*   `add_counter_suffix` (BOOLEAN, default: `True`): If `True`, an incrementing numerical suffix (e.g., `_00001`) is added to the filename to prevent overwriting existing files.
*   `caption_file_extension` (STRING, Optional, default: `".txt"`): The file extension for the optional caption file (e.g., `.txt`, `.caption`).
*   `caption` (STRING, Optional, Force Input: `True`): A string to save as a separate text file alongside the image. This can be used for image descriptions or metadata.

### Outputs:
*   `last_filename_saved` (STRING): The full path of the last image file that was saved.

### Usage:
Connect images to the `images` input. Configure the `filename_prefix` and `output_folder` as desired. You can also provide a `caption` string to be saved in a separate text file with the image. The `add_counter_suffix` option helps manage file versions.
