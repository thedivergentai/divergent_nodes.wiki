# Getting Started

Ready to upgrade your ComfyUI experience? Follow these steps to get **Divergent Nodes** up and running.

---

## 📦 1. Installation

Navigate to your `ComfyUI/custom_nodes/` directory and clone the repository:

```bash
cd ComfyUI/custom_nodes/
git clone https://github.com/thedivergentai/divergent_nodes.git divergent_nodes
```

> [!NOTE]
> **Already installed?** Update to the latest version:
> ```bash
> cd divergent_nodes
> git pull
> ```

---

## 🔧 2. Dependencies

We keep our dependencies minimal, but some nodes (like Gemini) require specific libraries. Install them using `pip`:

```bash
cd divergent_nodes
pip install -r requirements.txt
```

> [!IMPORTANT]
> **Python Environment:** Make sure you are using the same Python environment that ComfyUI uses (e.g., your `venv` or conda environment).

---

## 🔑 3. Configuration (Google API Key)

To use the **Gemini** nodes, you need a Google AI Studio API key.

### Get Your API Key
1. Visit [Google AI Studio](https://aistudio.google.com/app/apikey).
2. Sign in with your Google account.
3. Click **"Create API Key"**.
4. Copy the key.

### Configure the Key

#### Option A: `config.json` (Recommended)
Create a `config.json` file in the root of the `divergent_nodes` directory:

```json
{
  "GOOGLE_API_KEY": "AIzaSy..."
}
```

#### Option B: Environment Variable
Set the `GOOGLE_API_KEY` environment variable:

**Windows (PowerShell):**
```powershell
$env:GOOGLE_API_KEY="AIzaSy..."
```

**Linux/Mac:**
```bash
export GOOGLE_API_KEY="AIzaSy..."
```

> [!TIP]
> Both `config.json` and `.env` are included in `.gitignore` by default, so your secrets won't be accidentally committed.

---

## ✅ 4. Verification

Restart ComfyUI. If everything is installed correctly, you should see the following in your console logs:

```
[👽 Divergent] Loaded 10 nodes successfully.
```

### Check the Node Menu
1. Open ComfyUI in your browser.
2. Right-click to open the node menu.
3. Look for the **`Divergent Nodes 👽`** category.
4. You should see all nodes organized by subcategory (Gemini, Image, Text Utils, Utils).

---

## 🚨 Troubleshooting

### ❌ Nodes not appearing in ComfyUI
**Solution:**
1. Verify the installation path: `ComfyUI/custom_nodes/divergent_nodes/`.
2. Check that `requirements.txt` was installed correctly.
3. Restart ComfyUI completely (stop the server, not just refresh).

### ❌ Import errors (e.g., "No module named 'google.genai'")
**Solution:**
```bash
cd ComfyUI/custom_nodes/divergent_nodes
pip install -r requirements.txt --force-reinstall
```

### ❌ Gemini node shows "API key not found"
**Solution:**
1. Verify your `config.json` is in the correct location.
2. Check that the JSON is valid (use a JSON validator).
3. Restart ComfyUI after creating the config file.

---

## 🎉 Next Steps

You're ready! Check out the individual node documentation:
- [**Divergent Gemini Node**](Nodes/Gemini/Divergent-Gemini-Node) — Start with AI generation
- [**Image Info**](Nodes/Image-Tools/Image-Info) — Learn about your images
- [**Preview Text**](Nodes/Text-Tools/Preview-Text) — Debug your workflows
