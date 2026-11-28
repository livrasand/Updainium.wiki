# Contributing

This page summarizes the contribution guide for Updainium. Read the repository's [CONTRIBUTING.md](https://github.com/livrasand/Updainium/blob/master/CONTRIBUTING.md) in full before you open an issue or a pull request. For documentation in this wiki, see [Contributing to the User Manual](Contributing-to-the-User-Manual).

## Human-only policy

Generative AI tools are not permitted for any work on or about Updainium. This includes creating, modifying, translating, summarizing, or reviewing code, documentation, issues, comments, and pull requests. Automated accounts and agents must not publish or submit anything to the project. Contributions that break this rule may be closed or rejected, and the accounts involved may be blocked. The full rule is in [AI_POLICY.md](https://github.com/livrasand/Updainium/blob/master/AI_POLICY.md).

## Project constraints

Updainium is meant to be a fast, reliable, and hackable tool. Pull requests that add any of the following are rejected:

- AI features
- Telemetry
- Proprietary "collaboration" features
- A Contributor License Agreement (CLA)
- Terms of use
- Third-party licensing agreements
- Subscriptions
- Automatic installation or updates

## Ways to contribute

- **Bug reports:** open an issue with the bug report template.
- **Feature requests:** open an issue that describes the problem and your proposed solution. Keep the scope small.
- **Code:** submit a pull request, as described below.
- **Documentation:** corrections and clarifications are welcome.
- **Translations:** open an issue first to propose a change.

Search the existing issues before you open a new one.

## Development setup

Updainium is a [Tauri 2](https://v2.tauri.app/) desktop app with a [SvelteKit](https://svelte.dev/docs/kit) frontend.

### Prerequisites

- **Node.js 22** and npm.
- **Rust** (stable toolchain), installed with [rustup](https://rustup.rs/).
- The **Tauri system dependencies** for your operating system. See the [Tauri prerequisites guide](https://v2.tauri.app/start/prerequisites/).

### Install, run, and check

```bash
# Clone the repository, then from its root:
npm ci                 # install frontend dependencies
npm run tauri dev      # run the app with hot reload
npm run check          # type-check the frontend
npm test               # run the Node test suite
npm run test:rust      # run the Rust tests (cargo test)
npm run tauri build    # build a local bundle for your OS
```

Release bundles are built in CI for Linux (`.deb`, `.rpm`, `.AppImage`), Windows (`.msi`, `.exe`), and macOS (`.dmg`).

## Project layout

- `src/`: SvelteKit frontend. Pages are in `src/routes/`, and shared logic is in `src/lib/`.
- `src/lib/providers/`: release provider modules. They are registered in `src/lib/registry.ts`.
- `src-tauri/`: Rust backend, Tauri capabilities, and icons.
- `docs/`: user and developer documentation.
- `.github/workflows/`: CI and release pipelines.
- `static/`: static assets and screenshots.

## Coding conventions

- **Frontend:** TypeScript and Svelte 5 with strict checks. `npm run check` must pass.
- **Backend:** Rust, edition 2021. Run `cargo fmt` and `cargo clippy` in `src-tauri/`. Keep the code free of warnings.
- **Providers:** put provider modules in `src/lib/providers/`, register them in `src/lib/registry.ts`, and update `docs/providers.md` when behavior changes.
- **Style:** match the structure, naming, and patterns of the files you change. Prefer small, focused changes.
- **Dependencies:** add a new dependency only when it is clearly justified. New third-party services are out of scope.
- **Writing:** comments and docs are written in plain language.

## Branches and pull requests

The default branch is `master`, and it is protected. All changes go through a pull request.

1. Fork the repository, or create a branch if you have write access.
2. Create a topic branch from `master` with a descriptive name, such as `fix/source-scraping` or `feat/settings-page`.
3. Make your changes in small, self-contained commits.
4. Run `npm run check`, and `cargo fmt` and `cargo clippy` for Rust changes. Make sure the app builds and runs.
5. Open a pull request against `master`. Fill in the template, describe what changed and why, and link any related issue.
6. Respond to review. A maintainer reviews every pull request.

A good pull request has a clear description, a focused diff, and evidence that you built and tested the change. It must not add telemetry, third-party integrations, new terms, AI-generated code or text, or unrelated changes. Its checks must pass.

Merge commits, squash merges, and rebase merges are all supported. Head branches are deleted after a merge.

### Commit messages

Write short, imperative subjects, and add a body when the reasoning is not obvious:

```
fix: handle missing assets in GitHub releases
feat(settings): add preferred file extension per source
docs: clarify offline behavior
```

## Issue templates

- **Bug report** (`.github/ISSUE_TEMPLATE/bug_report.yml`): asks for prerequisites, a description, reproduction steps, screenshots or logs, your device, your OS, and the Updainium version.
- **Feature request** (`.github/ISSUE_TEMPLATE/feature_request.yml`): asks you to check existing issues, to consider whether the existing HTML source already covers the use case, and to describe any asset extraction or pseudo-version support a new source would need.
- **Release verification** (`.github/ISSUE_TEMPLATE/release_verification.yml`): a maintainer checklist for release testing. A workflow closes such issues when the author is not a maintainer or admin.

Blank issues are disabled, so use one of the templates.

## Security issues

Do not open a public issue for a vulnerability. Report it through the process in [Security](Security).

## Code of conduct

The project follows a Code of Conduct adapted from the Contributor Covenant v2.1. It describes the expected behavior and the enforcement steps. To report a concern, use the contact in the repository's `CODE_OF_CONDUCT.md`.

## Language

The project prefers communication in Spanish. Issues and pull requests may be written in Spanish or English.

## Licensing

Updainium is licensed under GPL-3.0-only. Your contribution is licensed under the same terms. There is no CLA, and you do not assign copyright. Do not submit code that you do not have the right to license, or code copied from a project with a license that is incompatible with GPL-3.0.
