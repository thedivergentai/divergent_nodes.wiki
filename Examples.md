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

## Example 2: Generating a Description of an Image

This example demonstrates how to use the **DolphinVision** node to generate a text description of an image.

**Workflow:**

1.  Add a `Load Image` node and load an image.
2.  Add a `DolphinVision` node.
3.  Connect the output of the `Load Image` node to the `image` input of the `DolphinVision` node.
4.  Add a `Text Input` node and enter a prompt (e.g., "Describe this image").
5.  Connect the output of the `Text Input` node to the `prompt` input of the `DolphinVision` node.
6.  Add a `Preview Text` node (or any other node that can display text).
7.  Connect the `text` output of the `DolphinVision` node to the input of the `Preview Text` node.

When you run the workflow, the `Preview Text` node will display the generated description of the image.
