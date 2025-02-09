# Divergent CLIP Token Counter Node

**Description:**

The **Divergent CLIP Token Counter** node provides a utility to accurately count the number of CLIP tokens in a given text string. This is invaluable for workflows where managing token counts is crucial, such as when working with language models that have token limits. By using the CLIP tokenizer, this node ensures precise token counting, mirroring how CLIP models process text.

**Inputs:**

*   **`text` (STRING, Multiline)**: The text string you want to analyze and count tokens for. Supports multiline input for convenience.

**Outputs:**

*   **`token_count` (INT)**: The total number of CLIP tokens identified in the input text.

**Usage:**

1.  In your ComfyUI workflow, add the "Divergent CLIP Token Counter" node.
2.  Connect a text-providing node (e.g., a `TextArea` or `Load Text File` node) to the `text` input of the **Divergent CLIP Token Counter**.
3.  The node will automatically process the text and output the `token_count`. You can then use this count for various purposes within your workflow, such as displaying it or using it in conditional logic.

**Advanced Usage:**

You can use the token count to create conditional logic in your ComfyUI workflow. For example, you could use a "Switch" node to choose different paths based on whether the token count exceeds a certain threshold.

**Implementation Details:**

The node utilizes the `CLIPTokenizer` from the `transformers` library to ensure accurate token counting, consistent with CLIP model expectations. It correctly handles special characters, multilingual text, and empty strings (returning 0 tokens for an empty string).
