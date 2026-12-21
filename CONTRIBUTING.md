# Contributing to Twoore L1

Thank you for helping audit and improve the chain. This project is
BSD-3-Clause licensed and intends to be publicly reviewable.

## Ways to contribute

- Test builds and report issues (see issue templates).
- Review code: consensus, RPC, wallet, p2p. Open audit notes in issues.
- Follow upstream security fixes: track the Cryptonote/Monero lineages this
  code derives from and open PRs to cherry-pick fixes.

## Pull request flow

1. Fork the repository, create a branch, commit with a descriptive message.
2. Run the build shown in `.github/workflows/ci.yml` locally first.
3. Open a PR against `main` using the PR template; CI must pass.
4. Keep derived code licensed (BSD-3 headers from upstream preserved).

## Style

- Follow the existing code layout and naming (Monero/Cryptonote conventions).
- No upstream-untracked protocol changes without a test and a release note.
- Never commit secrets, node identity, or personal data.

## Security

Vulnerabilities go through private vulnerability reporting — see SECURITY.md.
