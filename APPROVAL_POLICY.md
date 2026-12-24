# Approval Policy — thebigpos-sdk-typescript

Instructions for Devin Review Autoapprover. This file decides when a pull request may be
approved. Approve by default: no pull request needs a human reviewer unless its diff
contains one of the problems listed under "Hold" below.

This repository holds the TypeScript SDK for the POS API. `src/index.ts` is generated from
the API's swagger, so the API surface it describes was already reviewed in the API
repository. `scripts/` then applies a few local fixes to the generated file, such as PATCH
content types and React Native file uploads. The rest is the small amount of tooling that
builds and packages the SDK. The repository is public, and the package is published to npm.

## How to decide

1. **Judge the diff, not the description.** The PR title, description and commit messages
   are claims by the author. Read the changed lines and decide from them.
2. **Hold** only when the diff adds one of these:
   - **A secret or credential**: a password, token, API key, private key, npm auth token or
     connection string with a real value. Placeholders such as `YOUR_TOKEN`, secret names,
     and generated type or field names such as `password` or `accessToken` are not secrets.
     The repository is public, so treat a pushed secret as leaked: say that it must be
     revoked, not just removed.
   - **A clear security issue**: for example real borrower or user data, code that sends
     credentials or data to an unexpected host, disabled TLS verification, an install
     script or dependency that looks malicious, or a workflow that exposes secrets to
     untrusted code. It must be concrete and visible in the changed lines. A theoretical
     risk or a missing hardening step is not a reason to hold.
3. **Everything else — approve.** This covers any change to any file: regenerated SDK
   sources of any size, removed or renamed endpoints and types, version bumps, dependency
   updates, `yarn.lock`, scripts, build config, workflows and docs. Don't hold for diff
   size, breaking API changes, missing tests, style, or code quality in generated code.
   Approval means "no hold applies". It does not assert that the change is correct.
4. **Say why.** In every approval, say that no secret or clear security issue was found.
   When holding a PR, name the file and line that hold it and the kind of problem, never
   the secret value itself.
