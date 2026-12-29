---
name: update-dependencies
description: Update the tooling and package dependencies of this repository, with its check commands, landing rule and known blocked updates. Use when asked to update, bump or audit dependencies here, or when a dependency update is blocked.
---

# Update dependencies

<!-- workflow: example=update-dependencies version=2026-12-29 -->

Next.js site with Tailwind 4, managed with npm. There is no test suite.

## System tooling updates

1. Node is declared in `.mise.toml` and `.tool-versions`, both as an exact patch version. Keep these in step, together with `@types/node` where it is installed.
2. Prefer the latest patch of the newest LTS line the project supports, checked against the
   [release schedule](https://github.com/nodejs/Release/blob/main/schedule.json).
3. A new Node major always goes through a pull request.
4. Run npm through `mise exec --`.

## Package updates

1. Find outdated packages: `npx npm-check-updates`.
2. Keep exact versions.
3. Update patches and minors together. Take majors one at a time, after reading the migration guide.
4. Install with `npm install`, then verify:

   ```bash
   npm ci
   npx tsc --noEmit
   npx eslint .
   npm run build
   ```

5. Move `eslint`, `@eslint/js`, `eslint-config-next` and both `@typescript-eslint/*` packages as one set, and
   confirm with `npm ls typescript-eslint` that a single version remains.
6. If a direct `@typescript-eslint/*` bump fails with `ERESOLVE`, the lockfile still holds the old
   transitive version. Restore the direct versions, run `npm update typescript-eslint`, then bump again.
7. Never use `--force` or `--legacy-peer-deps`. When peers block an update, take the newest
   compatible release on the current line and record the blocker below.

## Landing

Pushing to `main` deploys production (Vercel), so dependency updates always go through a pull request.

Commit as `chore(deps): ...`. Look for an open dependency pull request first and reuse it when it fits.

## Known caveats and blocked updates

Recheck every entry on each run. Remove it once the blocker is gone, and add new ones in the same change as
`- <package> <version>: blocked by <reason> (evidence, date); recheck when <condition>.`

- `eslint` and `@eslint/js` 10: blocked by `eslint-plugin-jsx-a11y` 6.10.2, which supports ESLint through 9
  and is a direct dependency here (2026-12-14); recheck at its next release.
- `typescript` 7: blocked by `typescript-eslint` (through `eslint-config-next`), whose peer range is
  `>=4.8.4 <6.1.0` (2026-12-14); recheck when a release accepts 7. Installing, `tsc` and `next build` can
  all pass while ESLint fails, so always run lint.
- `npm run build` stops while prerendering `/` without `OPENWEATHER_API_KEY`, also on `main`, and a dummy
  key does not help (2026-12-14). Report the build as incomplete; do not invent a key.
