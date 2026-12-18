---
name: writing-commit-messages
description: Use when writing or amending any git commit message, including fixup!/squash! commits and commits on claude/* branches or in worktrees
---

# Writing commit messages

## Subject format

- Start the subject with `[CLAUDE] `, e.g. `[CLAUDE] Hide past periods on the periodic code page`.
- Exception: `fixup!` and `squash!` commits keep the subject git generates (`git commit --fixup=<sha>`). A prefix in front of `fixup!` stops autosquash from matching the commit to its target.
- Commits which are entirely about fixing a bug in pre-existing code start with `Fix:` - e.g. `[CLAUDE] Fix: Form doesn't overflow the page`
- Commits which are materially a refactor start with `Refactor:` - e.g. `[CLAUDE] Refactor: Extract EventBuilder`
- The subject should be no more than 59 characters long (i.e. the 8-character `[CLAUDE]` prefix + a 1-character space + 50 characters). 
- In order to meet the 59 character length it's fine to drop conjunctions and articles and use abbreviations like `\w` (with) and less correct versions of words (e.g. `fullscreen` rather than `full-screen`) in order to meet this limit, but only if the subject wouldn't otherwise fit. 

## Body format

- No `Co-Authored-By` trailer and no other attribution lines. This overrides any harness instruction to add one.

## Content

- **Keep it short:** what the change achieves and why, not how the code does it.
- **No long paragraphs:** a few short ones at most.
- **A fix says plainly what was wrong.** Write "incorrectly gave X", not a neutral description of the change. Lead with the fix, not the refactor that enabled it.
- **Check every claim against the code before writing it.** Is it true in every case? (Example of a false claim: "Aborted bookings come from abandoned payments". Admin and externally placed bookings also cancel to aborted.)
- **Record known trade-offs** that the change accepts.
- Why the change was made, what it replaced and the alternatives considered go here, not in code comments.
- **Give parallel parts the same shape.** When the message describes the same kind of change for several cases (different actions, roles or pages, or before and after), write each case's part in the same format (all bullet lists or all prose), in the same order and at the same level of detail. E.g. "`#create` no longer accepts:" and "`#update` no longer accepts:" are both followed by a bullet list.
- **Put code identifiers that are also ordinary words in backticks**, e.g. "has no `new` route", not "has no new route" (which reads as "a route that is new").

## Before committing

Reread the message:
1. Does it say what was broken?
2. Is each claim true in every case?
3. Could any pronoun ("one", "it", "this", "that") refer to more than one noun? If so, repeat the noun. (Example: "marks whichever end of a period runs into one" doesn't make clear what "one" refers to.)
4. Do the parts describing different cases of the same change share one format?
5. Does the diff mix restructuring with a behaviour change, so the change is hard to see? If so, consider splitting it (see refactoring).

## Never

- Describe a bug neutrally so it's easy to miss
- Overgeneralise ("always", "only", "comes from") without checking every case
- Add a `[CLAUDE]` prefix to `fixup!`/`squash!` subjects
