---
name: apply-guidelines
description: Check completed Port de Bruges changes against this repository's guidelines and recurring mistakes. Use before handing off or landing work, and after creating a pull request.
---

# Apply guidelines

<!-- workflow: example=apply-guidelines version=2026-12-30 -->

This checks a change against the repository's own rules. It does not replace a
general code review.

## Scope

Review the full change, including staged, unstaged, and new files. Once a pull
request exists, review its whole diff against the base branch.

## Checklist

Check the change against [AGENTS.md](../../../AGENTS.md) and the items below.
Skip items the change does not touch.

- [ ] Code for a data source stays in its own folder (`meetnet/`,
      `openWeather/`, `windfinder/`); shared code goes in `core/`.
- [ ] Browser-only APIs such as `document.cookie` are guarded, because `/` is
      prerendered.
- [ ] Units and conversions of wind data are correct. Kitesurfers use them to
      judge safety.
- [ ] No API key reaches the browser or the diff.

## Checks

Confirm that the checks relevant to the change passed: `npx tsc --noEmit`,
`npx eslint .` and, when the API keys are available, `npm run build`. `npm run
lint` rewrites files. There are no tests.

## Report

Report each issue with its location, observed behavior, and expected behavior.
Report in chat; do not post review comments on the pull request.

When reviewing your own work, fix issues in scope, repeat the affected checks,
and push the fixes to the pull request's branch if there is one. Mention
anything you could not verify.
