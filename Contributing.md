# Contributing to Divergent Nodes

We welcome contributions! Whether it's fixing a bug, adding a new feature, or improving documentation, we'd love your help.

---

## Development Setup

1. **Fork** the repository on GitHub.
2. **Clone** your fork locally.
3. **Install** dependencies: `pip install -r requirements.txt`.
4. **Link** to ComfyUI:
   - Symlink your development folder to `ComfyUI/custom_nodes/divergent_nodes`.

## Code Style

We follow a strict **"Human First"** code philosophy. Code should be readable, well-documented, and use the modern ComfyUI v3 schema.

### Rules of the Road
*   **v3 Schema Only:** All new nodes must use `io.ComfyNode`, `define_schema()`, and `@classmethod execute()`.
*   **Type Hinting:** Use strict type hints for everything (`str`, `int`, `Optional[torch.Tensor]`, etc.).
*   **Logging:** Use the detailed Divergent logger.
    ```python
    import logging
    logger = logging.getLogger(__name__)
    logger.info("👽 [MyNode] Doing something cool...")
    ```
*   **Categories:** Place nodes in subcategories under `Divergent Nodes 👽/`.

## Submitting a Pull Request

1. Create a new branch for your feature: `git checkout -b feature/amazing-feature`.
2. Commit your changes with clear messages.
3. Push to your fork.
4. Open a Pull Request against the `main` branch.

> [!TIP]
> Please include a screenshot or workflow example if you are adding a visual node!

---

## Big Thanks
Thank you for helping us build something different. 👽
