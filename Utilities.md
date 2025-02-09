# Utilities (Advanced)

This section documents the utility scripts provided in the `utils` directory. These utilities are primarily intended for advanced users and developers.

## `download_manager.py`

This module provides functions for downloading files and cloning repositories.

### `download_file(url, save_path)`

Downloads a file from a given URL.

**Arguments:**

*   `url` (str): The URL of the file to download.
*   `save_path` (str): The local path to save the downloaded file.

**Features:**

*   Progress bar display.
*   Chunked downloading for large files.
*   Resume support for interrupted downloads.

### `clone_repository(repo_url, save_path)`

Clones a repository from a given URL (supports GitHub and Hugging Face).

**Arguments:**

*   `repo_url` (str): The URL of the repository to clone.
*   `save_path` (str): The local path to clone the repository to.

**Features:**

*   Supports both GitHub and Hugging Face repositories.
*   Progress bar display for GitHub repositories.
*  Handles cloning using `git` for GitHub and `snapshot_download` for Hugging Face.

## `quantization_utils.py`

This module provides functions for quantizing models using the `bitsandbytes` library. This is used by the `DolphinVision` node for model quantization.

### `quantize_model(model_name, quantization_method="bitsandbytes", device="cuda", bits=8)`

Quantizes a model using the specified method.

**Arguments:**

*   `model_name` (str): Hugging Face Hub ID or path to the original model.
*   `quantization_method` (str): The quantization method to use (currently only "bitsandbytes" is supported).
*   `device` (str): "cpu" or "cuda".
*   `bits` (int): Number of bits for quantization (4 or 8).

**Features:**
* Uses `lru_cache` to cache quantized models, improving performance.
* Supports 8-bit and 4-bit quantization using `bitsandbytes`.

### `_apply_bitsandbytes_quantization(model, device, bits)`

Applies bitsandbytes quantization to the linear layers of a model. This is an internal function used by `quantize_model`.

### `unload_model(model)`
Unloads a given model from memory and clears the CUDA cache.
