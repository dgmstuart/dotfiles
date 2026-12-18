---
name: building-features
description: Use when implementing a feature or user-facing change that will span more than one commit, or when planning the commits for a feature branch - including work on claude/* branches and in worktrees
---

# Building features outside-in

Each behaviour commit is one outside-in TDD cycle that adds one scenario to the feature's system spec. The system spec grows commit by commit, so a reviewer reads each commit as "this is what the user can now do, and this is how".

**REQUIRED SUB-SKILL:** superpowers:test-driven-development for each red/green step.

## 1. Plan the slices

Before writing code, list the commits:
- **Behaviour commits:** one system-spec scenario name each, e.g. `when the guest account holder follows the emailed link / shows the sign-up form, filled in from their latest booking`
- **Refactor commits** that make a behaviour commit easy to write and to review, placed before it. For each behaviour commit, ask what rearrangement would make its diff small and obvious (see refactoring).

Order the behaviour commits so that slices where end users act for themselves come before slices where admins act for them (dockadmin bookings, lightweight bookings). Cover every admin entry point that creates the same kind of record, e.g. lightweight bookings as well as dockadmin guest bookings.

If several slices are similar and would each be only a line or two (e.g. the same layout applied to several pages), plan them as one commit, not one per page.

Changes that only swap a page's layout or styling get no new system scenario. Run the existing specs that cover those pages and check screenshots instead (see taking-pr-screenshots).

Get the user's approval on the list. Then work through it without stopping for review between commits.

Every behaviour commit is a vertical slice that the user can see. Logic (eligibility rules, calculations, queries) goes into the commit whose scenario needs it. A model or service with nothing using it yet is never a commit on its own.

## 2. One cycle per behaviour commit

1. Add the scenario to the feature's system spec (`spec/system/...`). Run it and watch it fail for the right reason.
2. Follow the failure down. For logic in models, services, forms and mailers, write a failing unit spec, make it pass, and repeat.
3. Controllers and views are covered by the system scenario alone.
4. Make the scenario pass. Run the feature's specs and `bin/rubocop` on the changed files.
5. Read the diff. If restructuring that doesn't change behaviour hides the change, move it into an earlier refactor commit (see refactoring).
6. Commit the scenario together with everything it drove out, following writing-commit-messages. If the slice accepts a known trade-off (e.g. an unauthenticated form can change a guest's language), state it in that commit's message, not only in the plan. Start the next cycle.

Sad paths a user can see (expired link, validation error) are scenarios. Edge cases a user can't see stay in unit specs.

## 3. Refactoring mid-cycle

When the next change would be easier or clearer if existing code were rearranged first, refactor before continuing the cycle:
- For a RuboCop metrics offence, follow resolving-metrics-offences.
- Otherwise follow refactoring: whether to split it out, how to shape the refactor commit, and how to set the cycle's work aside meanwhile.

To change a commit that's already on the branch, use fixing-up-earlier-commits.

## Stop and ask when

- A slice turns out to need splitting or reordering
- A design question comes up that the plan didn't settle
- A refactor is bigger than a small, mechanical extraction

## Never

- Write the code first and add specs or split into commits afterwards
- Commit behaviour that isn't in the system spec yet
- Make a prep commit of unused logic "for the next slice"
- Bury a behaviour change under restructuring in the same commit (see refactoring)
