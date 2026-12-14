# Security Policy

## Reporting a vulnerability

Please do not open a public issue containing real credentials or details
that would let someone drain or impersonate another operator's wallet.

Instead, contact the maintainer through GitHub
([@goodge123](https://github.com/goodge123)) with a description of the
issue, the affected file, and steps to reproduce using placeholder values.

## Handling credentials

- Secrets belong in local `config.json` / `narrative.env` files, which are
  gitignored. Start from `config.example.json` and fill in values locally.
- This program does not handle private keys; execution goes through
  Binance Agentic Wallet (`baw`) preview/confirmation. Do not add code
  paths that accept, store, or log private keys or mnemonics.
- If an API key or bot token was ever committed or shared, treat it as
  compromised: revoke or rotate it with the provider first, then clean up
  the history.
- Logs and issue reports should have API keys, bot tokens, and session
  data removed before sharing.
