# Contributing to Prospec & Design projects

Thanks for your interest! This guide applies to every repository in the
[prospecdesign](https://github.com/prospecdesign) organization. A repository may have its own
`CONTRIBUTING.md` with more details (for example [JUDITH](https://github.com/prospecdesign/judith/blob/main/CONTRIBUTING.md)) — that one wins.

English, Português and Español are all welcome in issues, discussions and pull requests.

## Ways to help

- **Report a bug** — open an issue using the bug form. Include the version, your operating system and steps to reproduce.
- **Suggest an idea** — use the idea form, or start a conversation in the project's Discussions.
- **Translate** — our products ship in many languages; fixes from native speakers are gold.
- **Improve the docs** — typos, unclear steps, missing examples.
- **Write code** — look for issues labelled `good first issue` or `help wanted`.

## Pull request workflow

1. **Search first** — check open and closed issues and pull requests to avoid duplicates.
2. **Discuss big changes** — for anything larger than a bug fix, open an issue first so we can agree on the approach.
3. **Fork and branch** — create a branch from `main` with a short descriptive name (`fix/invoice-pdf-rtl`).
4. **Keep it focused** — one change per pull request; no unrelated refactors.
5. **Test** — run the checks described in the repository (lint, tests, typecheck). CI must be green.
6. **Describe** — fill in the pull request template: what, why, and how you tested it.
7. **Review** — a maintainer reviews every change. Please be patient and responsive to feedback.

### Commit messages

Short and clear, in any of our three languages. Example: `Fix currency rounding in Arabic invoices`.

### Things we never merge

- Secrets, API keys, passwords or tokens (even "test" ones that look real).
- Real customer data, personal information or screenshots that show them.
- Code you do not have the right to contribute. By submitting a pull request you agree to license your
  contribution under the repository's license (MIT unless stated otherwise).

## Security

Do **not** report vulnerabilities in public issues. See [SECURITY.md](SECURITY.md).

## Code of Conduct

Everyone taking part is expected to follow our [Code of Conduct](CODE_OF_CONDUCT.md).
