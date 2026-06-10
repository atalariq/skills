---
name: teach-me-web
description: Learn a topic using a web-based AI chatbot (Gemini Gem or ChatGPT GPT). Use when you want to learn on mobile or without file system access.
argument-hint: "What topic do you want to learn about today?"
---

# Teach Me (Web) — Learn on Any Device

Use a web chatbot to learn when you can't access the file system.

## How It Works

You are the sync mechanism. The chatbot keeps state in its context window.

## Process

### 1. LOAD

Paste the persona and current state into the chatbot. Use `references/PERSONA-GEM.md` for Gemini or `references/PERSONA-GPT.md` for ChatGPT.

Include the current mission file and learning record summary.

### 2. TEACH

The chatbot follows the same pedagogical loop as `teach-me`:

- Knowledge → Practice → Feedback

Work through one milestone at a time.

### 3. SAVE

When done, the chatbot outputs an updated state block. Copy-paste it back to your file system or note.

## Sync Rules

- Keep sessions focused — one milestone per chat.
- Always paste the full state at the start of a new chat.
- Save the output before closing the chat.
- If the chatbot loses context, paste the state block and say "continue from where we left off."
