# commit-msg-check-action
This GitHub Action enforces consistent commit message formatting for Qualcomm projects. It currently supports the following validations:

- Commit Subject : Verifies that a subject line is present and does not exceed the specified character limit.
- Commit Body : Ensures a body is provided and that each line adheres to the defined word wrap limit.
- Check Blank Line Flag: When true, ensures a blank line between the commit subject, body, and the trailer block (`Signed-off-by:`, `Co-developed-by:`, `Assisted-by:`, …) for better readability. Trailers are recognised by shape (`Token: value`), so project-specific ones need no configuration, and — as with `git interpret-trailers` — they are expected to form one contiguous block with no blank lines between individual trailers.
- Strict Line Length Check Flag: When false, allows exceeding the character limit if the last word is a single token.
- Allow Empty Body Flag: Optional (default: false). When true, allows commit messages with only a subject line (and optional trailers such as `Signed-off-by:`), omitting a body. When false, the commit body requirement remains active.
- Skip Dependabot Flag: Optional (default: true). When true, the checks are skipped on pull requests opened by Dependabot. Dependabot writes its own commit messages, with long dependency paths in the subject and long URLs in the body, and their length cannot be configured, so these pull requests would otherwise always fail. Dependabot is identified by the pull request author (`dependabot[bot]`), which GitHub sets in the event payload and contributors cannot forge, rather than by the commit author, which anyone can set. Note that any commits pushed onto a Dependabot pull request by someone else are skipped too. Set to false to check Dependabot pull requests like any other.

# Why a custom action?

Before building this action, we evaluated established commit linters such as [commitlint](https://commitlint.js.org/) and [gitlint](https://jorisroovers.com/gitlint/). Both are mature tools. We still chose a dedicated implementation, for these reasons:

- **Verified actions only:** We prefer to use only GitHub-verified actions in our workflows. We did not find a GitHub-verified action for gitlint, which was the main reason for writing our own checker.
- **No extra toolchain in consuming repositories:** Repositories that use this action do not need to add a Node.js/npm or Python dependency setup of their own.
- **No per-repository setup:** You configure the action through its workflow inputs. Repositories do not need extra config files or dependency lockfiles.
- **Qualcomm-specific rules:** We can enforce Qualcomm commit message requirements, and add new ones, without fitting them into another tool's rule model.
- **Clear, actionable errors:** Because we own the validation logic, we control the error messages and can add more detailed guidance over time.
- **Room to grow:** We expect to add organization-specific rules and workflows that may not map cleanly onto existing linting frameworks.

**Trade-off:** Established tools have a large community and years of edge-case fixes behind them. Here, we maintain the checker ourselves. We will keep reviewing whether a custom checker is still justified as the project evolves. If you hit a case the checker handles badly, please [report an issue](../../issues).

# Usage
Create a new GitHub Actions workflow in your project, e.g. at .github/workflows/commit-check.yml

    name: Commit Msg Check Action

    on:
      pull_request:
        types: [opened, synchronize, reopened]

    jobs:
      check-commits:
        runs-on: ubuntu-latest
        permissions:
          contents: read
          pull-requests: read
        steps:
          - name: Check out repository
            uses: actions/checkout@v4
            with:
              ref: ${{ github.event.pull_request.head.sha }}
              fetch-depth: 0

          - name: Commit Check
            uses: qualcomm/commit-msg-check-action@main
            with:
              base: ${{ github.event.pull_request.base.sha }}
              head: ${{ github.event.pull_request.head.sha }}
              body-char-limit: 72
              sub-char-limit: 72
              check-blank-line: true
              strict-line-length-check: true
              allow-empty-body: false
              skip-dependabot: true


## Getting in Contact

If you have questions, suggestions, or issues related to this project, there are several ways to reach out:

* [Report an Issue on GitHub](../../issues)
* [Open a Discussion on GitHub](../../discussions)
* [E-mail us](mailto:ynancher@qti.qualcomm.com,lint.core@qti.qualcomm.com) for general questions

## License

commit-msg-check-action is licensed under the [BSD-3-Clause-Clear License](https://spdx.org/licenses/BSD-3-Clause-Clear.html). See [LICENSE.txt](LICENSE.txt) for the full license text.
