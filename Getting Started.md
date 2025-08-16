# 🚀 Getting Started with Divergent Nodes

This comprehensive guide will walk you through the process of installing and setting up Divergent Nodes, ensuring you can quickly begin enhancing your ComfyUI workflows.

## 📥 Installation

Follow these steps to get Divergent Nodes up and running:

1.  **Navigate to ComfyUI `custom_nodes` Directory:**
    Open your terminal or command prompt and change your current directory to the `custom_nodes` folder within your ComfyUI installation. This is typically located at `ComfyUI/custom_nodes/`.

    ```powershell
    cd path/to/your/ComfyUI/custom_nodes
    ```

2.  **Clone the Repository:**
    Clone the Divergent Nodes repository into this directory. This will create a new folder named `divergent_nodes` inside `custom_nodes`.

    ```powershell
    git clone https://github.com/thedivergentai/divergent_nodes.git divergent_nodes
    ```
    *Alternatively, you can download the repository as a ZIP file from GitHub and extract its contents into the `custom_nodes` directory, ensuring the main folder is named `divergent_nodes`.*

3.  **Install Dependencies:**
    Navigate into the newly cloned `divergent_nodes` directory and install the required Python packages using `pip`. It's highly recommended to do this within a Python virtual environment to avoid conflicts with other projects.

    ```powershell
    cd divergent_nodes
    pip install -r requirements.txt
    ```
    *If you encounter issues, consider creating and activating a virtual environment first:*
    ```powershell
    # From within the 'divergent_nodes' directory
    python -m venv venv
    .\venv\Scripts\activate # On Windows PowerShell
    # Then run:
    pip install -r requirements.txt
    ```

4.  **Set up API Key (for Gemini Node):**
    The `Divergent Gemini Node` requires a Google AI Studio API key. You have two recommended methods for setting this up:

    *   **Recommended: Using `config.json` (Preferred)**
        Create or update a file named `config.json` directly within the `divergent_nodes` directory (the same directory where `requirements.txt` is located). Add your Google AI Studio API key in the following JSON format:
        ```json
        {
          "GOOGLE_API_KEY": "YOUR_API_KEY_HERE"
        }
        ```
        *Refer to `example_config.json` in the `source/` directory for guidance.*

    *   **Alternatively: Using `.env` (Less Preferred)**
        Create a file named `.env` in the `divergent_nodes` directory (this directory). Add your Google AI Studio API key in the following format:
        ```
        GOOGLE_API_KEY=YOUR_API_KEY_HERE
        ```
        *Refer to `.env.example` in the `source/` directory for guidance.*

    **Important Security Note:** Both `config.json` and `.env` files are included in the `.gitignore` and will **not** be tracked by Git. This helps prevent your API key from being accidentally committed to a public repository.

5.  **Restart ComfyUI:**
    To ensure ComfyUI recognizes and loads the newly installed Divergent Nodes and their configurations, it is crucial to restart the ComfyUI application. Close any running ComfyUI instances and launch it again.

## 🎉 You're Ready!

Once ComfyUI has restarted, you should find the Divergent Nodes available in the "Add Node" menu under the `Divergent AI 👽` category. Start exploring and enhancing your workflows!
