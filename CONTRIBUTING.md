# Contributing

Thanks for helping improve AgentID Sniper.

## Setup

```bash
git clone https://github.com/goodge123/agentid-sniper-ours.git
cd agentid-sniper-ours
cp config.example.json config.json
```

Fill in `config.json` (and `narrative.env` if you use it) with your own
values. Both files are gitignored; never commit them or paste real API
keys, bot tokens, or wallet credentials into issues or pull requests.
This program executes through Binance Agentic Wallet (`baw`) and does not
handle private keys — please keep it that way in any change.

## Before opening a pull request

- Run syntax checks over the entry points:

  ```bash
  node --check watch.mjs
  node --check login.mjs
  ```

- Keep changes focused: one fix or feature per pull request.
- Describe what changed, why, and how you tested it. Changes touching the
  free-mint path, the contract audit gate, gas limits, or the paid-project
  analysis must explain how the existing safety checks are preserved
  (paid projects are monitor-and-analyze only, never auto-minted).
- Update `README.md` when behavior, configuration, or safety rules change.
  Configuration examples must use placeholders only.

## Reporting bugs

Use the bug report issue template and include your Node version, the
relevant log lines with secrets removed, and whether the project involved
was on the free or paid path.
