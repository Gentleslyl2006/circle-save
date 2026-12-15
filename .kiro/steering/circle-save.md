# Circle Save

A rotating savings circle on Stellar. Members contribute each round and one member receives the pot. Open source, testnet only.

## Stack

Rust + soroban-sdk (contracts/), Next.js + TypeScript + Tailwind (web/), Smart Account Kit for passkeys, OpenZeppelin Relayer for fees, Circom for proofs.

## Rules

- Check current official docs before using any Stellar API. Do not guess.
- Build contracts with `stellar contract build`, never plain cargo build.
- Every state-changing function checks authorization.
- Every feature has tests, including failure cases.
- Never write secrets or API keys into code or commits.
- Small changes. Stop after each task so the user can review and commit.

See `AGENTS.md` for layout, build, test, and deploy commands.
