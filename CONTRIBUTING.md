# Contributing to Quarter

Thanks for helping. This is the default guide for every Quarter repository. A repository with its own
CONTRIBUTING.md adds its build and test steps there; follow that file first.

- **Questions, ideas and "how do I"** go to [Discussions](https://github.com/quarterso/quarter/discussions).
- **Bugs and concrete feature requests** are issues. Issues labelled **good first issue** are small, well scoped and
  a good way in.
- **Security problems** never go in a public issue. See [SECURITY.md](SECURITY.md).

Everyone here follows the [code of conduct](CODE_OF_CONDUCT.md).

Never attach a real bank file, account number or customer name to an issue or pull request. Use synthetic files.

## Code rules

- Smallest correct change, in the style of the file you are in.
- Tests with every change. A fix comes with a test that fails without it.
- No dead code, no commented-out code, no code for a need nobody has yet.
- No new dependency without a reason in the pull request.
- A user-visible change adds a line to the repository's CHANGELOG.md, if it has one.
- Plain, short sentences in docs and error messages.

## Sign-off

Quarter uses the Developer Certificate of Origin (https://developercertificate.org) and has no contributor license
agreement. Sign off every commit with `git commit -s`. The `Signed-off-by` line states that you wrote the change or
have the right to submit it under the repository's license.
