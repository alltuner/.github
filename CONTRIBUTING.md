# Contributing

Thanks for taking the time to help. This guide applies to all All Tuner open source tools (selfmail, silicate, cookietuner, git-sprout, mise-completions-sync and vacant). A repo with its own `CONTRIBUTING.md` overrides it.

## Before you start

- For a small fix (a typo, a clear bug, a docs correction), open a PR directly.
- For anything bigger (a new feature, a behavior change, a refactor), open an issue first. We can agree on the approach before you spend time on code.
- Look through existing issues and PRs to avoid duplicates.

## Sending a pull request

- Keep PRs small and focused: one change per PR. Unrelated cleanups go in their own PR.
- Make the PR title a [Conventional Commit](https://www.conventionalcommits.org/), for example `fix: handle empty config file` or `feat: add --json output`. The repos check the title, and release-please builds the changelog and picks the version bump from it.
- Run the repo's own checks before you push. Each repo has a `justfile`, so run `just` to list the tasks, then run the lint and test ones (usually `just check` and `just test`).
- Add tests for any change in behavior. A bug fix should include a test that fails without the fix.
- Update the README or docs when the change affects how people use the tool.
- Fill in the PR template. It is short.

## CI on your first PR

GitHub does not run CI on a first-time contributor's PR until a maintainer approves it. This is normal. We will approve it as soon as we can, so you don't need to ping us.

## AI-assisted work

You are welcome to use AI tools. Please say so in the PR description, and tell us which tool and roughly how you used it. You must understand every line you submit and be able to explain it in review. We may close PRs that look generated and unchecked.

## Security issues

Do not report vulnerabilities in public issues or PRs. Follow our [security policy](https://github.com/alltuner/.github/security/policy) instead.

## Conduct

Everyone taking part is expected to follow our [Code of Conduct](https://github.com/alltuner/.github/blob/main/CODE_OF_CONDUCT.md).

## License

By contributing, you agree that your contribution is licensed under the license of the repo you contribute to.
