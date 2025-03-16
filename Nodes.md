# Nodes

This section provides detailed documentation for each of the Divergent Nodes.

## Divergent CLIP Token Counter

**Description:** Accurately count CLIP tokens in a text string. Essential for workflows with token limits.

**Inputs:**

*   `text` (STRING, Multiline): The text to count tokens from.

**Outputs:**

*   `token_count` (INT): The number of CLIP tokens in the text.

**Key Features:** Zero token handling, robust text processing, CLIP standard compliance.

## UTF8 Encoder

**Description:** Ensures text is encoded in UTF-8 format to prevent workflow errors caused by incorrect character encoding.

**Inputs:**

*   `text` (STRING): The text to encode in UTF-8.

**Outputs:**

*   `text` (STRING): The UTF-8 encoded text.

**Key Features:** Handles potential decoding issues, ensures consistent text encoding.
