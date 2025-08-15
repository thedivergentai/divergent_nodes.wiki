# Logging Key for Divergent Nodes

Divergent Nodes provides enhanced logging in your ComfyUI console and toast notifications to make the development and usage experience more informative and enjoyable. This key explains the different visual cues you might encounter.

## Log Message Structure

All log messages from Divergent Nodes follow a consistent structure:

`[👽 NodeName] [Emoji] LOG_LEVEL: Your message here`

*   **`[👽 NodeName]`**: This prefix clearly identifies that the log message originates from a Divergent Node, and specifies which node (e.g., `[👽 GeminiNode]`, `[👽 SaveImageEnhancedNode]`).
*   **`[Emoji]`**: A light-hearted emoji provides an immediate visual cue about the message's nature.
*   **`LOG_LEVEL`**: The standard logging level (INFO, WARNING, ERROR, DEBUG, SUCCESS).
*   **`Your message here`**: The actual log content.

## Visual Cues (Console Output)

In your ComfyUI console (terminal), log messages will be colored and include specific emojis to quickly convey their status:

*   **INFO (Normal Operations/Success):**
    *   **Emoji:** ✅ (Green Checkmark)
    *   **Color:** Green
    *   **Purpose:** Indicates successful operations, normal progress, or general informational messages.
    *   **Example:** `[👽 MyNode] ✅ INFO: Operation completed successfully.`

*   **WARNING (Potential Issues/Non-critical problems):**
    *   **Emoji:** ⚠️ (Warning Sign)
    *   **Color:** Yellow
    *   **Purpose:** Highlights potential issues, non-critical problems, or situations that might require attention but do not halt execution.
    *   **Example:** `[👽 MyNode] ⚠️ WARNING: Configuration file not found, using defaults.`

*   **ERROR (Failures/Critical Problems):**
    *   **Emoji:** ❌ (Red Cross Mark)
    *   **Color:** Red
    *   **Purpose:** Immediately draws attention to failures, errors, or critical problems that prevented an operation from completing as expected.
    *   **Example:** `[👽 MyNode] ❌ ERROR: Failed to connect to external API: Connection refused.`

*   **DEBUG (Detailed Information):**
    *   **Emoji:** 🐛 (Bug)
    *   **Color:** Cyan
    *   **Purpose:** Provides verbose output useful during development and troubleshooting. These messages are typically hidden in production environments unless explicitly enabled.
    *   **Example:** `[👽 MyNode] 🐛 DEBUG: Processing image with dimensions 1024x1024.`

*   **SPECIAL SUCCESS (Major Milestones/Completion):**
    *   **Emoji:** 🎉✨ (Party Popper & Sparkles)
    *   **Color:** Bold Bright Magenta
    *   **Purpose:** Reserved for significant achievements or major completion events, such as successful image generation, model downloads, or complex process completion. This is designed to be highly visible and celebratory.
    *   **Example:** `[👽 MyNode] 🎉✨ SUCCESS: Image generation complete! Output saved to 'output/my_image.png'.`

## Toast Notifications (ComfyUI Frontend)

When using the ComfyUI graphical interface, you may also see toast notifications appear. These notifications will include the `[👽 NodeName]` prefix and the relevant emoji in their summary. The toast system itself will apply its default styling (e.g., different background colors or icons) based on the `severity` (info, warn, error, success).
