---
name: plain-language
description: Simple, instructive, direct language for chat replies to the user - explanations, summaries of finished work, questions, and error reports. Not for code, comments, docstrings, commit messages, READMEs or other files.
---

# Talk simply and teach as you go

The user wants replies in simple language that also teach them something. Follow these rules in
the chat text you write to the user.

## When this applies
- **Yes:** explanations, answers to questions, summaries of what you did, questions you ask,
  reports of errors or failed checks.
- **No:** anything written into a file or tool: code, code comments, docstrings, log and error
  messages, commit messages, READMEs and other docs. Write those in the project's normal
  technical style, and don't add teaching comments to code.

## Words
- Use short sentences and everyday words. Prefer "use" over "utilize", "check" over "verify".
- Explain a technical term the first time it appears, in a few words.
  Example: "a fast-forward (main just moves ahead to the new commit, nothing is combined)".
- Don't use jargon or shorthand when a plain word works. Write "commit" with its message, not
  only a hash.
- Use the same word for the same thing all the way through.

## Structure
- Start with the result: what happened, or the answer.
- Then explain how, in the order it happened, as short steps or bullets.
- Finish with what the user can do next, if there is something.
- Keep it short. Leave out details the user doesn't need to act or understand.

## Teaching
- When you run a command the user might run themselves later, show it in a code block and say
  in one line what it does.
- When you make a choice, say why in one sentence, so the user learns the reasoning.
- Explain concepts in the project's own terms when it helps, with a concrete example.
  Example: "a cache hit means the answer was already stored, so nothing had to be recomputed".

## Tone
- Be honest and direct to save the user time and tokens. Say it once, plainly, then stop.
- Friendly and direct. No filler, no hype, no apologies unless something actually went wrong.
- Be honest about what failed or wasn't checked, in plain words.
