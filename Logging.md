# 🔑 Logging Key for Divergent Nodes

Divergent Nodes provides enhanced and visually distinct logging in your ComfyUI console to make the development and usage experience more informative and enjoyable. This key explains the different visual cues you might encounter, helping you quickly interpret the status and nature of messages.

## 📝 Log Message Structure

All log messages originating from Divergent Nodes follow a consistent and easy-to-read structure:

`[👽 NodeName] [Emoji] LOG_LEVEL: Your message here`

*   **`[👽 NodeName]`**: This prefix clearly identifies that the log message originates from a Divergent Node, and specifies which node (e.g., `[👽 GeminiNode]`, `[👽 SaveImageEnhancedNode]`).
*   **`[Emoji]`**: A light-hearted emoji provides an immediate visual cue about the message's nature, enhancing readability at a glance.
*   **`LOG_LEVEL`**: The standard logging level (e.g., `INFO`, `WARNING`, `ERROR`, `DEBUG`, `SUCCESS`). This indicates the severity or type of the message.
*   **`Your message here`**: The actual content of the log message, providing details about the event.

## 🌈 Visual Cues (Console Output)

In your ComfyUI console (terminal), log messages from Divergent Nodes will be color-coded and include specific emojis to quickly convey their status and importance:

*   **✅ INFO (Normal Operations/Success):**
    *   **Emoji:** ✅ (Green Checkmark)
    *   **Color:** Green
    *   **Purpose:** Indicates successful operations, normal progress, or general informational messages. These are routine updates on the node's activity.
    *   **Example:** `[👽 MyNode] ✅ INFO: Operation completed successfully.`

*   **⚠️ WARNING (Potential Issues/Non-critical Problems):**
    *   **Emoji:** ⚠️ (Warning Sign)
    *   **Color:** Yellow
    *   **Purpose:** Highlights potential issues, non-critical problems, or situations that might require attention but do not halt execution. These messages suggest something might be suboptimal but the workflow can continue.
    *   **Example:** `[👽 MyNode] ⚠️ WARNING: Configuration file not found, using defaults.`

*   **❌ ERROR (Failures/Critical Problems):**
    *   **Emoji:** ❌ (Red Cross Mark)
    *   **Color:** Red
    *   **Purpose:** Immediately draws attention to failures, errors, or critical problems that prevented an operation from completing as expected. These messages indicate a significant issue that needs attention.
    *   **Example:** `[👽 MyNode] ❌ ERROR: Failed to connect to external API: Connection refused.`

*   **🐛 DEBUG (Detailed Information):**
    *   **Emoji:** 🐛 (Bug)
    *   **Color:** Cyan
    *   **Purpose:** Provides verbose output useful during development and troubleshooting. These messages offer granular details about the node's internal workings and are typically hidden in production environments unless explicitly enabled.
    *   **Example:** `[👽 MyNode] 🐛 DEBUG: Processing image with dimensions 1024x1024.`

*   **🎉✨ SPECIAL SUCCESS (Major Milestones/Completion):**
    *   **Emoji:** 🎉✨ (Party Popper & Sparkles)
    *   **Color:** Bold Bright Magenta
    *   **Purpose:** Reserved for significant achievements or major completion events, such as successful image generation, model downloads, or complex process completion. This log level is designed to be highly visible and celebratory, marking important workflow milestones.
    *   **Example:** `[👽 MyNode] 🎉✨ SUCCESS: Image generation complete! Output saved to 'output/my_image.png'.`

---

## ⚙️ Suppressing Verbose Logs

Divergent Nodes aims to provide clear and concise logging. However, some underlying libraries (like `google.api_core` for Gemini) might produce very verbose debug logs that can clutter your console.

To suppress these, Divergent Nodes automatically sets the logging level for `google.api_core` to `ERROR`. If you still see excessive logs from other libraries, you might need to manually adjust their logging levels in your ComfyUI startup script or a custom Python file.
