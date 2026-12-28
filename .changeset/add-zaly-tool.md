---
"ai-launcher": minor
---

Add zaly tool auto-detection support

Added zaly to KNOWN_TOOLS for automatic detection when installed (`npm install -g @zaly/cli`). Zaly is a conversational coding agent from folke that supports prompt-based launch with `zaly -p '<prompt>'`, which runs one turn in a fresh, unsaved session. The prompt goes as the `-p` value, matching the existing pattern used by kimi/devin.
