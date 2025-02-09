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
