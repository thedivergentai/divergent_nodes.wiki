# Examples

This page provides examples of how to use Divergent Nodes in your ComfyUI workflows.

## Divergent CLIP Token Counter Example

This example demonstrates how to use the **Divergent CLIP Token Counter** node to count the tokens in a text prompt.

**Inputs:**

*   `text` (STRING, Multiline): The text to count tokens from.

**Outputs:**

*   `token_count` (INT): The number of CLIP tokens in the text.

**Workflow:**

1.  Add a `Text Input` node and enter your prompt (e.g., "A photo of a cat sitting on a mat").
2.  Add a `Divergent CLIP Token Counter` node.
3.  Connect the output of the `Text Input` node to the `text` input of the `Divergent CLIP Token Counter` node.
4.  Add a `Preview Text` node (or any other node that can display text).
5.  Connect the `token_count` output of the `Divergent CLIP Token Counter` node to the input of the `Preview Text` node.

When you run the workflow, the `Preview Text` node will display the number of CLIP tokens in your prompt.

## UTF8 Encoder Example

This example demonstrates how to use the **UTF8 Encoder** node to ensure text is encoded in UTF-8 format.

**Inputs:**

*   `text` (STRING): The text to encode in UTF-8.

**Outputs:**

*   `text` (STRING): The UTF-8 encoded text.

**Workflow:**

1. Add a `Text Input` node and enter your text (e.g., "This is a test string").
2. Add a `UTF8 Encoder` node.
3. Connect the output of the `Text Input` node to the `text` input of the `UTF8 Encoder` node.
4. Add a `Preview Text` node (or any other node that can display text).
5. Connect the `text` output of the `UTF8 Encoder` node to the input of the `Preview Text` node.

When you run the workflow, the `Preview Text` node will display the UTF-8 encoded text.
