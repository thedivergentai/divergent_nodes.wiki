# 📖 Glossary of Terms

This glossary provides definitions for key terms and concepts related to Divergent Nodes and the broader ComfyUI / AI image generation ecosystem. Understanding these terms will help you navigate the wiki and utilize the nodes more effectively.

---

## A

*   **API (Application Programming Interface):** A set of rules and protocols for building and interacting with software applications. Divergent Nodes uses APIs to connect to external services like Google Gemini and KoboldCpp.
*   **Aesthetic Score:** A quantitative measure of an image's perceived beauty or artistic quality, often determined by AI models like MusiQ.

---

## C

*   **Category (ComfyUI Node):** A label used in ComfyUI to group similar nodes together in the add node menu (e.g., `Divergent AI 👽/Text Utils`).
*   **CFG (Classifier Free Guidance):** A parameter in diffusion models that controls how strongly the generated image adheres to the text prompt. Higher CFG values generally result in images that are more aligned with the prompt but can sometimes lead to less diversity.
*   **Checkpoint (Model):** A large, pre-trained diffusion model file (e.g., `.ckpt`, `.safetensors`) that forms the base for image generation.
*   **CLIP (Contrastive Language-Image Pre-training):** An AI model developed by OpenAI that learns visual concepts from natural language supervision. It's used for tasks like text-to-image generation and image-text matching.
*   **CLIP Token:** The smallest unit of text that a CLIP model processes. Text prompts are broken down into these tokens.
*   **COMBO (ComfyUI Input Type):** An input type in ComfyUI that presents a dropdown list of predefined options.
*   **CONDITIONING (ComfyUI Data Type):** Data that guides the image generation process, typically derived from text prompts (positive and negative conditioning).
*   **ComfyUI:** A powerful and modular stable diffusion GUI that allows users to design and execute complex AI image generation workflows using a node-based interface.

---

## D

*   **Diffusion Model:** A type of generative AI model that learns to create data (like images) by iteratively denoising a random signal.
*   **Divergent Nodes:** A collection of custom nodes for ComfyUI, designed to extend its functionality with external AI integrations and utility tools.

---

## E

*   **Environment Variable:** A dynamic-named value that can affect the way running processes behave. Often used to store sensitive information like API keys (e.g., `GOOGLE_API_KEY`).

---

## F

*   **FLOAT (ComfyUI Input Type):** An input type in ComfyUI that accepts floating-point numbers (decimals).
*   **Force Input (ComfyUI Parameter):** A parameter for node inputs that forces the input slot to always be visible, even if it has a default value.

---

## G

*   **Gemini API:** Google's API for accessing their Gemini family of large language models, capable of text and multimodal (text + image) generation.
*   **Generative AI:** Artificial intelligence that can produce new content, such as images, text, audio, or video.
*   **Google AI Studio:** A web-based tool for prototyping and building with Google's generative AI models, including Gemini.

---

## I

*   **IMAGE (ComfyUI Data Type):** Data type representing an image, typically a PyTorch tensor.
*   **INT (ComfyUI Input Type):** An input type in ComfyUI that accepts integer (whole) numbers.

---

## K

*   **KoboldCpp:** A local AI text generation server that allows users to run large language models (LLMs) on their own hardware, often used for creative writing and role-playing.
*   **KSampler:** A core ComfyUI node responsible for the actual image generation process, taking latent images, conditioning, and sampling parameters to produce a final latent image.

---

## L

*   **Latent Image:** A compressed, abstract representation of an image within the latent space of a diffusion model. Image generation typically happens in this space before being decoded into a visible image.
*   **LoRA (Low-Rank Adaptation):** A technique used to fine-tune large pre-trained models (like Stable Diffusion) with a small number of additional parameters, allowing for efficient customization without retraining the entire model.
*   **Logging:** The process of recording events or messages during a program's execution, useful for debugging, monitoring, and understanding behavior.

---

## M

*   **Model (ComfyUI Data Type):** Represents a loaded diffusion model (e.g., a checkpoint).
*   **Multimodal Model:** An AI model capable of processing and generating content across multiple modalities, such as text and images (e.g., Gemini Pro Vision).
*   **MusiQ:** A Google AI model designed to score the aesthetic and technical quality of images.

---

## N

*   **Node (ComfyUI):** A block in the ComfyUI workflow graph that performs a specific operation, taking inputs and producing outputs.
*   **Nucleus Sampling (top_p):** A text generation parameter that selects tokens from the smallest possible set whose cumulative probability exceeds a certain threshold `p`.

---

## P

*   **PIL (Pillow):** A Python Imaging Library fork, widely used for image processing tasks.
*   **Prompt Engineering:** The art and science of crafting effective text prompts to guide generative AI models to produce desired outputs.
*   **PyTorch:** An open-source machine learning framework widely used for deep learning applications, including diffusion models.

---

## R

*   **Repetition Penalty:** A parameter in text generation that discourages the model from repeating phrases or words.

---

## S

*   **Sampler (ComfyUI):** An algorithm used in the KSampler node to iteratively refine the latent image during the diffusion process (e.g., `euler`, `dpmpp_2m`).
*   **Scheduler (ComfyUI):** Works in conjunction with a sampler to control the noise schedule during the diffusion process (e.g., `normal`, `karras`).
*   **Seed:** A numerical value that initializes the random number generator in a diffusion model, ensuring reproducibility of generated images. Using the same seed with the same parameters will produce the same image.
*   **STRING (ComfyUI Input Type):** An input type in ComfyUI that accepts text.

---

## T

*   **Technical Score:** A quantitative measure of an image's technical quality, assessing aspects like sharpness, noise, and compression artifacts, often determined by AI models like MusiQ.
*   **Temperature:** A parameter in generative models that controls the randomness or creativity of the output. Higher temperatures lead to more diverse and unpredictable results.
*   **Token:** A fundamental unit of text or data processed by an AI model.
*   **Top-K Sampling:** A text generation parameter that limits the selection of the next token to the `k` most probable tokens.

---

## V

*   **VAE (Variational Autoencoder):** A component in diffusion models responsible for encoding images into a compressed latent representation and decoding latent representations back into visible images.
*   **Virtual Environment:** An isolated Python environment that allows you to manage dependencies for different projects separately, preventing conflicts.

---

## W

*   **Workflow (ComfyUI):** A graph of connected nodes that defines a sequence of operations for image generation or other AI tasks.
*   **XY Plot:** A visual comparison grid generated by varying two parameters (X and Y axes) across a series of image generations. Useful for hyperparameter tuning and experimentation.
