# 🛠️ Troubleshooting & FAQ

This page addresses common issues and frequently asked questions about Divergent Nodes. If you encounter a problem not listed here, please refer to the [Contributing](Contributing.md) section for how to report an issue.

---

## ❓ General Issues

### 1. Nodes Not Appearing in ComfyUI:

*   **Ensure Correct Installation Path:** Double-check that you have cloned the repository into the correct `custom_nodes` directory within your ComfyUI installation (e.g., `ComfyUI/custom_nodes/divergent_nodes`).
*   **Restart ComfyUI:** A full restart of the ComfyUI application is crucial for it to recognize newly installed custom nodes.
*   **Check for Errors in Console:** Look for any error messages (especially `ERROR` or `WARNING` level logs) in the ComfyUI console or terminal window during startup. These messages can provide critical clues about what might be going wrong (e.g., missing dependencies, syntax errors). Refer to the [Logging Key](Logging.md) for understanding log messages.

### 2. Dependency Installation Problems:

*   **Use `pip install -r requirements.txt` Correctly:** Make sure you have navigated to the `divergent_nodes` directory (within `custom_nodes`) before running this command.
    ```powershell
    cd path/to/your/ComfyUI/custom_nodes/divergent_nodes
    pip install -r requirements.txt
    ```
*   **Virtual Environment (Highly Recommended):** Consider using a Python virtual environment (e.g., `venv` or `conda`) to isolate the dependencies for this project. This prevents conflicts with other Python projects or system-wide packages.
    ```powershell
    # From within the 'divergent_nodes' directory
    python -m venv venv
    .\venv\Scripts\activate # On Windows PowerShell
    pip install -r requirements.txt
    ```
*   **Internet Connection:** Ensure you have an active internet connection to download packages from PyPI.

### 3. "ModuleNotFoundError" or "ImportError":

*   **Check Python Environment:** Ensure you are running ComfyUI with the correct Python environment where the required packages (listed in `requirements.txt`) are installed. If you used a virtual environment, make sure it's activated before launching ComfyUI.
*   **Reinstall Dependencies:** Try reinstalling the dependencies using `pip install -r requirements.txt` to ensure all packages are correctly installed and linked.
*   **Corrupted Installation:** In rare cases, a corrupted package installation might occur. Try uninstalling and reinstalling the problematic package: `pip uninstall <package_name> ; pip install <package_name>`.

### 4. Unexpected Node Behavior / Incorrect Outputs:

*   **Check Node Inputs:** Carefully verify that you have connected the correct inputs to the node and that the input values are of the expected type and format. Incorrect data types or values are a common source of issues.
*   **Consult Node Documentation:** Refer to the [Nodes Reference](Nodes.md) section of this wiki for detailed information about each node's inputs, outputs, and expected behavior. Pay close attention to parameter ranges and specific requirements.
*   **Review Console Logs:** Check the ComfyUI console for any `WARNING` or `ERROR` messages that might indicate issues during the node's execution.
*   **Simplify Workflow:** Temporarily simplify your workflow to isolate the problematic node. Test it with minimal inputs to see if the issue persists.
*   **Report Issues:** If you encounter a bug or unexpected behavior that is not covered here, please report it on the [GitHub repository](https://github.com/thedivergentai/divergent_nodes/issues) with as much detail as possible (workflow, inputs, console logs, steps to reproduce).

---

## 🔑 Specific Node Issues

### Gemini Node: "API Key Not Set" or Authentication Errors

*   **Verify API Key Setup:** Double-check that your `GOOGLE_API_KEY` is correctly placed in `config.json` or `.env` within the `divergent_nodes` directory. Ensure there are no typos or extra spaces.
*   **Restart ComfyUI:** Always restart ComfyUI after modifying `config.json` or `.env`.
*   **Check Key Validity:** Ensure your Google AI Studio API key is valid and has the necessary permissions. You can test it directly via Google's API Playground.
*   **Network Connectivity:** Confirm that your system has internet access and can reach the Google Gemini API endpoints.

### Gemini Node: `MAX_TOKENS` Error or Truncated Output

*   **`max_output_tokens` vs. `thinking_token_budget`:** If `extended_thinking` is `True` and `thinking_token_budget` is set to a positive value, the `max_output_tokens` parameter applies *only* to the generated response, as the thinking tokens are budgeted separately. However, if `thinking_token_budget` is `-1` (automatic), then `max_output_tokens` is a total limit for *both* the generated response and thoughts.
*   **Adjust Parameters:** If you encounter `MAX_TOKENS` errors, consider increasing `max_output_tokens` for the response, or if `thinking_token_budget` is `-1`, try setting it to a specific positive value to reserve tokens for thoughts, or `0` to disable thinking.
*   **Simplify Prompt:** A very long or complex prompt might consume a significant portion of the token budget for internal processing. Try simplifying your prompt.

### MusiQ Node: Model Download Issues or TensorFlow Warnings

*   **Internet Connection:** Ensure stable internet connectivity for model downloads.
*   **Dependencies:** Confirm `tensorflow` and `tensorflow_hub` are correctly installed via `requirements.txt`.
*   **Disk Space:** Ensure you have sufficient disk space for the model files.
*   **TensorFlow Warnings:** Divergent Nodes attempts to suppress common TensorFlow deprecation warnings. If you still see excessive warnings, they are usually harmless and can be ignored.

### Save Image Enhanced (DN) Node: `OSError: [Errno 22] Invalid argument`

*   **Invalid Characters in Filename/Folder:** This error typically occurs when the `filename_prefix` or `output_folder` contains characters that are not allowed in file paths on your operating system (e.g., `\ / : * ? " < > |`).
*   **Excessive Path Length:** Windows has a path length limit (around 260 characters). Ensure your combined `output_folder` and `filename_prefix` do not exceed this limit.
*   **Sanitization:** The node includes internal filename sanitization, but extremely unusual characters or very long paths might still cause issues. Try simplifying your naming conventions.

---

## 💡 General Tips

*   **Keep ComfyUI and Divergent Nodes Updated:** Regularly pull the latest changes from the GitHub repositories to benefit from bug fixes, new features, and performance improvements.
*   **Read the Wiki:** This wiki is your primary resource! Many questions can be answered by thoroughly reading the relevant sections.
*   **Community Support:** If you're stuck, the ComfyUI community (e.g., Discord, forums) is a great place to ask for help. When asking, provide as much detail as possible, including your workflow, inputs, and console logs.
