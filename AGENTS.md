# Agent instructions: thebigpos-sdk-typescript

## What this is

The TypeScript client for The Big POS API, published to npm as `@matech/thebigpos-sdk`. Almost all of it is one file, `src/index.ts`, generated from the API's Swagger spec with `swagger-typescript-api`. This repository and the npm package are public: never add secrets, internal data or customer names.

## Branches, commits and pull requests

The team's PR, branching, label and commit rules live in `MortgageAutomationTechnologies/claude-plugins` (private) under `dev/context/`, not in this repo. Read them before you create a branch, commit or open a PR:

```bash
# PR rules
gh api repos/MortgageAutomationTechnologies/claude-plugins/contents/dev/context/pr-standards.md -H "Accept: application/vnd.github.raw"
# Same command with branching-strategy.md (branches, labels, tags, hotfixes) and commit-standards.md (commit messages)
```

PRs here target `develop`. A manual `release/X.Y.Z` branch also gets a PR to `main` ([docs/sdk_generation.md](docs/sdk_generation.md), step 9).

## Layout

```
src/index.ts                               generated client: types, HttpClient and the Api class
scripts/apply-json-patch-content-type.js   fixes applied to src/index.ts after generation
index.js                                   CommonJS entry, loads dist/index.cjs
docs/sdk_generation.md                     manual release steps
.github/workflows/ci.yml                   installs and builds on every PR
.husky/pre-commit                          runs the fix-up script and the build on commit
dist/                                      build output, ignored by Git
```

## Build and check

```bash
yarn install --frozen-lockfile
yarn build
```

There are no tests or linter. `yarn build` compiles to `dist/`, bundles the CommonJS entry and checks that it exports `Api`. CI runs the same two commands on Node 22.

## Regenerate the client

Follow [README.md](README.md#generate-sdk-from-swagger): generate from the spec, run the fix-up script **with the same spec**, then build. The script:

- sets the content type of every `PATCH` method from the spec;
- lets a JSON Patch `Operation` carry any value;
- makes file uploads work in React Native. If it can't find the code it needs to change, it stops with an error. Update the script then; don't skip it.

## Easy to get wrong

- **Don't edit `src/index.ts` by hand.** The next generation overwrites it. A lasting change goes in the API's spec or in the fix-up script.
- **Without a spec, the fix-up script skips the `PATCH` content types** and only prints a warning. Step 3 of `docs/sdk_generation.md` runs it that way; the README has the full command.
- **The client in this repo is older than the one on npm.** A job in the API's repository checks out this repo, generates the client from the current spec, builds it and publishes it, and commits nothing back. To see what a published version contains, read the npm package, not `src/index.ts` or the `version` here.
- **That job uses this repo's scripts and `package.json` from more than one branch** (`develop`, `staging` or `main`, depending on what triggered it). A fix to either reaches every published version only once it is on all three.
- **A passing build doesn't prove the types are right.** The generated file starts with `// @ts-nocheck`, so the compiler doesn't report type errors in it.
- **The pre-commit hook runs `git add .`**, so a commit includes every change in the folder. Check `git status` first. `yarn install` turns the hook on; `HUSKY=0 yarn install` doesn't.
- **`axios` is a peer dependency.** The app that uses the SDK provides it.
- **Only `dist`, `src` and `index.js` are published**, besides the files npm always includes. Add anything else a consumer needs to `files` in `package.json`.
