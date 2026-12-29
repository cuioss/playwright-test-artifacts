# AGENTS.md

`@cuioss/playwright-test-artifacts` is a standalone npm package of Playwright test artifact infrastructure: browser
console, error and network log capture per test, screenshots at the start and end of each test, artifact files in
`testInfo.outputDir`, and a fixture factory.

## Build

- Install: `npm ci`
- Tests with coverage: `npm test` (`node --test` with `c8`, which writes `coverage/lcov.info` for SonarCloud)
- Lint: `npm run lint`
- Format check: `npm run format:check`

## Conventions

- ES modules only.
- `@playwright/test` stays a peer dependency and is not bundled.

## Releases

Merging a change of `release.current-version` in `.github/project.yml` publishes the package to npm
(`.github/workflows/release.yml`). The workflow writes that version into `package.json`, so do not bump the version
there by hand.

## Git Workflow

`main` is protected. Never push to it directly.

1. Create a branch (`feature/`, `fix/` or `chore/` prefix): `git checkout -b <branch-name>`
2. Commit: `git add <files> && git commit -m "<message>"`
3. Push: `git push -u origin <branch-name>`
4. Open the PR: `gh pr create --repo cuioss/playwright-test-artifacts --head <branch-name> --base main --title "<title>" --body "<body>"`
5. Wait for CI and the automated review: `gh pr checks --watch`
6. Read the review comments, both inline (`gh api repos/cuioss/playwright-test-artifacts/pulls/<pr-number>/comments`) and summary
   (`gh pr view <pr-number> --comments`). For each one:
   - clearly valid and fixable: fix it, commit, push, reply explaining the fix, and resolve the comment
   - disagree or out of scope: reply explaining why, then resolve the comment
   - uncertain (not 100% confident): ask the user before acting

   Every comment gets a reply (the fix, or the reason for not fixing) and is resolved.
7. Do not enable auto-merge unless the user explicitly asks. Wait for their approval.
8. After the merge: `git checkout main && git pull`
