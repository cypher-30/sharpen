---
name: sharpen
description: Turn a rough, vague or rambling request into a clear prompt. Use when the user runs /sharpen, asks for help wording a prompt, or asks for a prompt to paste into a new session or another AI.
---

# Sharpen a request

Rough request: $ARGUMENTS

If that is empty, use the request the user just described. If there isn't one, ask what they want done.

Typos and run-on sentences don't matter. Missing information does. Find what is missing, fill in what you can, and ask only about the rest.

## 1. Pull the request apart

List every separate ask. Long messages often hide one in the middle of a sentence or after "also". Keep all of them, and keep questions separate from tasks.

## 2. Check for these six things

1. **Where it is.** Exact folder, file, link or app. Look for it yourself before asking.
2. **What is true now.** What exists, what was already tried, what the user sees on screen.
3. **What they want instead.** The result, described so that someone could recognise it.
4. **What must not change.** Files, features, wording or decisions to leave alone.
5. **The real source.** The brief, marking scheme, error text, screenshot or example. The original beats a summary of it.
6. **How to tell it worked.** A check on the real thing: run it, open it, read it back.

## 3. Ask about gaps that matter

Ask at most three questions, and only where a different answer would change the work. Give a suggested answer with each. For anything smaller, pick a sensible default and state it in the prompt as an assumption.

Never invent facts, requirements or file names to fill a gap.

## 4. Write the prompt

Put it in one code block, ready to copy. Use plain sentences in the user's own voice. Include only the parts that apply; a small request should stay one or two sentences.

```
[What I want, in one sentence.]

Where: [paths, links]
Now: [current state, what was tried]
Tasks:
1. ...
2. ...
Leave alone: ...
Done when: [a check on the real thing]
```

Below it, say in one or two lines what was missing from the original, so the user learns to include it next time. Then ask whether to run it now. Don't start the work before they answer.

## Example

Rough: "the menu thing in my notes app is broken again fix it and also make it look nicer"

Sharpened:

```
Fix the right-click menu in my notes app, then suggest how to improve its look.

Where: the notes-app folder, menu code in src/menu
Now: the menu opens partly behind the taskbar. The last fix changed nothing I could see. Screenshot attached.
Tasks:
1. Find the cause before changing code, and tell me what it is.
2. Fix it so the whole menu sits above the taskbar.
3. Show me two or three options for the look. Don't build one yet.
Leave alone: the menu items and their order
Done when: you have opened the menu in the running app and it is fully visible
```

What was missing: what "broken" looks like, and that the last fix didn't work.
