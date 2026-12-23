# AGENTS.md

Instructions for AI coding agents working in this repository.

## Rules for everyone

AI tools are welcome for exploring the codebase, drafting changes, and writing tests. The person you're working for is responsible for the result.

- **Follow the code standards** in [CONTRIBUTING.md](./CONTRIBUTING.md).
- **Tell the person what to test by hand.** This repository has no automated tests.

## Rules for external contributors

These apply to external contributors working from a fork.

- **The person must understand and review everything** before it is submitted, including pull requests, issues, and discussions.
- **The person must understand and review the pull request description** and make sure it accurately describes the change.
- **Keep the change scoped** to the problem being solved. No drive-by refactors, formatting changes, or unrelated fixes.
- **Make sure there is an issue first.** Bug fixes need an open issue, and features need an [issue](https://github.com/resend/resend-wordpress/issues) where a maintainer agreed to them. If there is none, tell the person to open one before writing code.
- **Don't mass-submit low-quality pull requests.** We treat that as spam and may close them and block the account.

## Before handing the change back

Run this from the repository root and fix what fails:

```sh
composer run lint
```
