---
name: humanizer
description: >-
  Rewrites a message other people will read so it sounds like its writer, not a model, with
  blader/humanizer's patterns, and adds no facts. Use only for an email, a chat post, PR or issue
  text, or a review or ticket comment, or when asked to humanize a text.
---

# Humanizer

Applies [blader/humanizer](https://github.com/blader/humanizer) to text written for other people.
Its text ships unchanged in `references/upstream/humanizer.md`; this file decides when it applies
and what wins over it.

## When to use

- A message someone other than the user reads: an email, a chat or channel post, an announcement, a
  status or recognition note, a pull request or issue description, and a comment on a pull request,
  issue, review, or ticket.
- A text the user asks to humanize by name.

Not for the reply to the user in the chat, documents, code comments, commit messages, agent
instructions (skills, `AGENTS.md`, prompts), code, or data. In a reply that holds both a message and
words to the user, only the message follows this skill.

## How

Read `references/upstream/humanizer.md` whole, then draft or rewrite the text by it. These rules
come first where it says otherwise:

1. Add nothing that the source, the user, or the work at hand did not give: no fact, detail,
   example, number, reaction, or opinion. Where a sentence needs a detail you lack, write a simpler
   sentence or ask.
2. Keep every name, number, date, version, link, code span, command, path, quote, and mention
   exactly. Keep every supported claim and caveat, and the doubt the source states, such as "may" or
   "likely". Cut background the reader already has, but keep what they need to check or act on a
   claim, such as a count, a query, or a link; when unsure, keep it.
3. Keep the destination's format and the text's language: Markdown where GitHub or the chat client
   renders it, plain text for email. A format another skill or the repository sets, such as a
   review's labels or a pull request template's sections, wins: rewrite only the prose inside it.
4. Words the user wrote stay theirs: change them only when asked, and quote them verbatim.
5. Leave a text with no tells as it is, and give a short message no added structure.
6. Write to a file only when the user asks to edit that file. Otherwise return only the message's
   final text, as its embedded mode does, beside anything else the reply owes the user. When the
   user asks to review a text, return what its default mode returns: the first rewrite, the tells
   that survived, and the final version.
