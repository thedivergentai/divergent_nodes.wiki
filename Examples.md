# Examples

This page provides examples of how to use Divergent Nodes in your ComfyUI workflows.

## Example 1: Counting Tokens in a Prompt

This example demonstrates how to use the **Divergent CLIP Token Counter** node to count the tokens in a text prompt.

**Workflow:**

1.  Add a `Text Input` node and enter your prompt (e.g., "A photo of a cat sitting on a mat").
2.  Add a `Divergent CLIP Token Counter` node.
3.  Connect the output of the `Text Input` node to the `text` input of the `Divergent CLIP Token Counter` node.
4.  Add a `Preview Text` node (or any other node that can display text).
5.  Connect the `token_count` output of the `Divergent CLIP Token Counter` node to the input of the `Preview Text` node.

When you run the workflow, the `Preview Text` node will display the number of CLIP tokens in your prompt.
