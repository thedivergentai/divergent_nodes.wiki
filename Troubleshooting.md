# Troubleshooting/FAQ

This page addresses common issues and frequently asked questions about Divergent Nodes.

**1. Nodes Not Appearing in ComfyUI:**

*   **Ensure Correct Installation:** Double-check that you have cloned the repository into the correct `custom_nodes` directory within your ComfyUI installation.
*   **Restart ComfyUI:**  A restart is crucial for ComfyUI to recognize new custom nodes.
*   **Check for Errors:** Look for any error messages in the ComfyUI console or terminal window during startup. These messages can provide clues about what might be going wrong.

**2. Dependency Installation Problems:**

*   **Use `pip install -r requirements.txt`:**  Make sure you have navigated to the `divergent_nodes` directory (within `custom_nodes`) before running this command.
*   **Virtual Environment (Recommended):** Consider using a virtual environment (e.g., `venv` or `conda`) to isolate the dependencies for this project and avoid conflicts with other Python projects.

**3. Model Download Issues:**

* **Internet Connection:** Ensure you have a stable internet connection during the initial run, as the DolphinVision 7b model needs to be downloaded.
* **Firewall/Proxy:** If you are behind a firewall or proxy, you may need to configure your system or environment variables to allow access to Hugging Face (where the model is hosted).

**4.  "ModuleNotFoundError" or "ImportError":**

*   **Check Python Environment:** Ensure you are using the correct Python environment where the required packages (listed in `requirements.txt`) are installed.
* **Reinstall Dependencies:** Try reinstalling the dependencies using `pip install -r requirements.txt`.

**5.  Unexpected Node Behavior:**

* **Check Node Inputs:** Ensure you have connected the correct inputs to the node and that the input values are of the expected type.
* **Consult Node Documentation:** Refer to the [Nodes](Nodes) section of this wiki for detailed information about each node's inputs, outputs, and behavior.
* **Report Issues:** If you encounter a bug or unexpected behavior that is not covered here, please report it on the GitHub repository.
