# Homebrew tap of mikekosulin

| Formula | What it is |
|---|---|
| [kanareika](https://github.com/mikekosulin/kanareika) | Agentless, read-only security audit of servers over SSH |
| [dq](https://github.com/mikekosulin/dq) | Offline documentation search for the terminal and AI agents |

```bash
brew install mikekosulin/tap/kanareika
brew install mikekosulin/tap/dq
```

or `brew tap mikekosulin/tap`, then `brew install kanareika` or `brew install dq`. macOS and Linux (arm64, amd64);
`brew upgrade` picks up new releases.

The formulas install the release binaries and are generated: `bin/formula.sh` and `bin/dq-formula.sh` write them from
a release's `SHA256SUMS`, and `.github/workflows/update.yml` runs them for the latest releases every six hours. Do not
edit them by hand. Problems with a tool itself: [kanareika issues](https://github.com/mikekosulin/kanareika/issues/new/choose),
[dq issues](https://github.com/mikekosulin/dq/issues/new/choose).
