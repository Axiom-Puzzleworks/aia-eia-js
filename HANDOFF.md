<!-- cspell:ignore handoff Puzzleworks Gotchas OSSL deasync EINVAL distutils -->

# Session handoff

Written 2026-12-05 at the end of an exploration session. Read this first when picking the project back up.

## Goal

Explore the Canadian Algorithmic Impact Assessment (AIA) tool, run a mock assessment locally, and decide how to modify and republish it. The code is MIT licensed, so editing and republishing is permitted.

## Repository state

- Branch `main` (renamed from `master` on 2026-12-05), working tree clean, in sync with `origin/main`. The `upstream` remote was removed; re-add it with `git remote add upstream https://github.com/canada-ca/aia-eia-js.git` if needed.
- `origin` is a fork (`Axiom-Puzzleworks/aia-eia-js`). `upstream` is the Government of Canada project (`canada-ca/aia-eia-js`).
- `axiom-verity/` holds Excel, Word and PDF derivatives of the questions and weightings (commit `00ae388`). This session did not touch them.
- This session made no lasting changes to tracked files. Early edits to the `serve` and `build` scripts in `package.json` were reverted because they broke Node 16.

## What the tool is

- Vue 2, TypeScript and vue-cli 4 (webpack 4), with SurveyJS (`survey-vue`) rendering the questionnaire.
- All questions, answers and scoring weights live in `src/survey-enfr.json`. Answer values use the form `item<#>-<weight>`.
- Views are in `src/views` (`Home.vue`, `Results.vue`) and components in `src/components`.
- Impact level is derived from a raw impact score and a mitigation score on the Results page.
- Branding: the Government of Canada template comes from `public/helper/wet.js`. The README explains how to remove it. The Canada wordmark and graphics are not covered by the MIT licence.

## How to run it locally

This is the setup that worked, on Windows with nvm-windows:

```powershell
nvm install 16.20.2
nvm use 16.20.2
node -v
npm install --ignore-scripts
npm run serve
```

Then open `http://localhost:8080` and click **Start** on the welcome page.

Gotchas found:

- Node 16 needs no special flags. On Node 17 or later, webpack 4 fails with `ERR_OSSL_EVP_UNSUPPORTED` unless `NODE_OPTIONS=--openssl-legacy-provider` is set. On Node 16 that same flag is rejected, so do not set it there.
- `npm install` fails on the native module `deasync`. It is only used by `vue-jest`, for unit tests. On Node 24 it fails with `spawn EINVAL`. On Node 16 it fails because Python 3.12 or later has no `distutils`. Using `--ignore-scripts` skips it.
- After `nvm use`, check `node -v`. In the tool shell used by this session the switch did not take effect, so a new terminal may be needed.
- `.claude/launch.json` is a local preview config. It is gitignored and optional.

## Verified in this session

- The dev server compiles with only prettier lint warnings (about 25) and no type errors.
- The welcome page renders and **Start** opens page 1 of 13 (Project Details, with the department list).
- Console noise that did not block anything: a `linkProjectAnchor` undefined warning from `Home.vue`, and a `SurveyPage` mounted-hook error about `innerHTML`. Neither was investigated.

## Not done or not verified

- No full mock assessment. The Results page, scoring, French mode, Save and Upload JSON were not exercised.
- `npm run build`, `npm run lint` and `npm run test:unit` were not run.
- Commit `add98be` ("Build on Node 24 with legacy OpenSSL provider") was made outside this session. It moves CI, the GitHub Pages deploy and the markdown lint workflow to Node 24, and sets the legacy OpenSSL flag in CI and the Dockerfile. This session did not verify it. Two risks to check:
  - The workflows run `npm ci` without `--ignore-scripts`, and `deasync` failed to build on Node 24 in this session. CI may fail at install.
  - The commit message cites a Node.js security release. This session did not verify that claim.
- The upstream project pins Node 16 in CI. Decide whether to follow it or keep the Node 24 change.

## Suggested next steps

1. Check the CI result for `add98be` on GitHub. If install fails on `deasync`, either use `npm ci --ignore-scripts` in the workflows or replace `vue-jest`.
2. Run the full mock assessment: pick answers across all 13 pages, then check the Results page, the score breakdown, French mode, and Save then Upload JSON.
3. Read `src/survey-enfr.json` and the score logic in `src/store.ts` and `src/components/Score.vue` to understand how weights become an impact level.
4. Decide the modification goals, then edit `src/survey-enfr.json` (the SurveyJS Builder can help, but the weight convention is non-standard).
5. Before republishing: remove or replace the Government of Canada branding, update `package.json` and README attribution, and keep the MIT licence notice.
6. Decide whether to modernise the toolchain. `npm audit` reports about 190 findings, mostly in dev tooling.
