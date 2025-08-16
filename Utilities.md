# ⚙️ Utilities (Advanced)

This section documents the utility scripts and modules provided in the `source/shared_utils/` directory, as well as other relevant advanced utilities within the Divergent Nodes project. These utilities are primarily intended for advanced users and developers who wish to understand the internal workings, contribute to the codebase, or leverage these functions in custom scripts.

---

## 📁 `source/shared_utils/` Modules

These modules contain reusable functions that support the core functionality of various Divergent Nodes.

### `config_manager.py`

This module provides functions for loading and managing configuration settings, typically from a `config.json` file. It's used to securely retrieve API keys and other global settings required by nodes.

### `console_io.py`

This module provides utility functions for console input/output operations, including standardized logging functions that integrate with the enhanced logging system of Divergent Nodes. It ensures consistent message formatting and coloring in the ComfyUI console.

### `image_conversion.py`

This module provides essential utility functions for converting image formats, such as between PyTorch tensors (ComfyUI's native image format) and PIL (Pillow) Images. This is crucial for nodes that interact with external APIs or libraries that expect different image representations.

### `logging_utils.py`

This module is responsible for configuring and managing the enhanced logging system within the Divergent Nodes project. It sets up custom log formatters, handlers, and ensures that node-specific logs are clearly identifiable and visually distinct in the ComfyUI console.

### `text_encoding_utils.py`

This module provides utility functions for handling text encoding, primarily ensuring UTF-8 compatibility for text strings. This is important for preventing encoding-related errors when processing prompts or other text data, especially when interacting with external APIs.

---

## 🧪 Testing Utilities

The `tests/` directory contains unit tests for various components of Divergent Nodes. While not directly used in ComfyUI workflows, these are vital for developers.

### Mocking

*   **Purpose:** To isolate units of code for testing by simulating the behavior of external dependencies (like APIs, file system operations, or other ComfyUI nodes).
*   **Tools:** Python's `unittest.mock` module, including `patch` and `MagicMock`.

### Test Structure

*   Test files often mirror the `source/` directory structure (e.g., `tests/google_ai/test_gemini_utils.py`).
*   `sys.path` modification is used in test files to allow direct imports from the `source/` directory.

---

## 🌐 Git Repository Management

For developers contributing to the project, understanding the Git repository structure and conventions is important.

*   **Main Project Repository:** The primary source code for Divergent Nodes resides in the `source/` directory. All `git commit` and `git push` operations for the main project should be executed from within this directory.
*   **Wiki Repository:** This wiki (`divergent_nodes.wiki/`) is treated as a separate Git repository. Changes to wiki files require separate `git commit` and `git push` operations from the `divergent_nodes.wiki/` directory.
*   **"Dubious Ownership" Error:** If you encounter a "dubious ownership" error when running Git commands, you may need to add the repository path to Git's safe directories:
    ```powershell
    git config --global --add safe.directory d:/Development/divergent_nodes
    ```
    And similarly for the wiki:
    ```powershell
    git config --global --add safe.directory d:/Development/divergent_nodes/divergent_nodes.wiki
    ```
    *Replace `d:/Development/divergent_nodes` with your actual project root path.*
