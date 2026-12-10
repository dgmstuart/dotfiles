---
name: choosing-specs-to-run
description: Use when deciding which specs to run locally after changing code in Dockspot - before committing, handing over or reporting a change as tested, including on claude/* branches and in worktrees
---

# Choosing which specs to run

Run everything the change could break, and nothing else. Broad sweeps are CI's job.

## 1. The change's own specs

- The spec for each changed file (model, service, policy, form, component), and the request spec for each changed controller.
- The feature's system spec.
- `spec/lib/i18n_spec.rb` if anything under `config/locales` changed.

## 2. Specs affected elsewhere

For each changed method, class, scope, validation, permission, partial, component, factory trait or translation key, ask "who else uses this?":

1. Find the callers: `git grep -n "<name>" -- app lib config`.
2. Find specs that use it directly: `git grep -ln "<name>" -- spec`.
3. Add the specs for those callers: their unit or request specs, and a system spec for each page that renders a changed partial or component.

Things that are easy to miss:
- A changed permission is checked by controllers, views and sidebar links, not just the page you were working on.
- A changed validation or callback reaches every place that saves that model. Run the specs that hit the changed condition, not every spec that creates a record.
- A renamed or moved translation key can be used by other views and mailers.

## 3. Report what ran

- If the impact is too wide to list (e.g. a validation on `User`), run the specs closest to the change and leave the rest to CI.
- In the report, say what you ran, and what you left to CI and why.

## Never

- Run whole directories "to be safe", e.g. every system spec that mentions a word
- Report a change as tested without saying which specs ran
