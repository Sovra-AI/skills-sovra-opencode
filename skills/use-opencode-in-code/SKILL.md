---
name: use-opencode-in-code
description: Use when someone asks how to make OpenCode do the coding in a Sovra project, how to switch between OpenCode and Sovra's own helper, what changes when OpenCode codes, how to change its model, or whether Undo, permissions and memory still work with it.
metadata:
  sovra-title: Code with OpenCode
  sovra-example: How do I get OpenCode to do the coding in my project?
---

# Code with OpenCode in Sovra

Explain this in the person's own terms; it is a short answer, not a lesson. Nothing
here needs a command.

## Choosing it

1. Open **Code** and a project.
2. Press **More**.
3. Under **Who does the coding**, choose **OpenCode**. Choose **Sovra** there to go
   back. Typing `/coding-helper OpenCode` or `/coding-helper Sovra` does the same. The
   choice is kept with the project, so different projects can use different helpers.

It can only be changed between requests, not while the helper is working. If the list
says "not set up yet" beside OpenCode, use the `set-up-opencode` skill.

## What stays the same

- Every step, change and plan shows in the conversation, with the files beside it.
- **Ask first**, **Edits allowed**, **Plan only** and **Auto**, beside the message box,
  decide what may happen without asking. When OpenCode asks whether it may do
  something, Sovra's rules answer for the person, so the same cards appear.
- **Stop** stops it. **Undo** puts the files back as the request found them.
- It can search what Sovra remembers about the person and their work; that shows as a
  **Search memory** step.
- The language chosen for new code, and the board the project is for, are told to it.

## What is different

- OpenCode brings its own models, from the AI services connected in it. Its choices
  appear under **More** after the first request, where Sovra's **Model** was.
- It follows `AGENTS.md` files and its own settings in `opencode.json`. Rules there
  about what it may do without asking are OpenCode's own and apply before it asks
  Sovra.
- Goals (`/goal`) and summarising the conversation need Sovra's own helper.
- Changing to OpenCode part-way tells it what was said so far. Going back to Sovra's
  own helper carries on from where that helper left off, so say what changed in
  between if it matters.
- What it costs is between the person and the AI service they connected, not anything
  set in Sovra's **Models**.
