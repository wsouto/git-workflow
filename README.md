# Git Workflow

An agent skill for practicing team-style Git as a solo developer: issues and short-lived branches, focused commits, self-review, pull requests and CI, safe recovery, and versioned releases. It works offline for local Git tasks and doesn't depend on other skills.

## Install

From the project where you want to use it, run:

```sh
npx skills add wsouto/git-workflow --skill git-workflow
```

If you already have the `skills` CLI installed, omit `npx`. Review the [skill instructions](git-workflow/SKILL.md) before installing.

## Try it

- “Draft an issue for this bug, then a PR description that closes it once the fix is ready.”
- “Help me split these mixed edits into reviewable commits. Don't change the index.”
- “Review my branch like a teammate. What should I check before merging?”
- “This fix removes a public field. What version should I release, and what should the changelog say?”

The skill follows your project's rules and stops at the action you requested. Asking for an issue draft, commit message, PR description, or release plan doesn't change the repo or open anything on your forge.
