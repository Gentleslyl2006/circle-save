# Agent instructions

## Project

A rotating savings circle on Stellar. Members contribute each round and one member receives the pot. Open source, testnet only.

## Stack

- Contracts: Rust + `soroban-sdk` under `contracts/` (one crate per contract, workspace members of the root `Cargo.toml`)
- Frontend: Next.js + TypeScript + Tailwind under `web/`
- Passkeys: Smart Account Kit
- Gas fees: OpenZeppelin Relayer
- Proofs: Circom

## Rules

- Check current official docs before using any Stellar API. Do not guess.
- Build contracts with `stellar contract build`, never plain `cargo build --target wasm32v1-none`.
- Every state-changing contract function checks authorization.
- Every feature has tests, including failure cases.
- Never write secrets or API keys into code or commits.
- Small changes. Stop after each task so the user can review and commit.

## Layout

- `Cargo.toml` — workspace root; contract crates inherit `soroban-sdk` from here
- `contracts/<name>/src/lib.rs` — contract implementation (`#![no_std]`)
- `contracts/<name>/src/test.rs` — host-side unit tests
- `web/` — Next.js frontend; see `web/AGENTS.md` for Next.js-specific caveats

## Build

From the workspace root:

```sh
stellar contract build
```

That compiles every `cdylib` member to WASM. Artifacts land in `target/wasm32v1-none/release/*.wasm`. Build one crate with `stellar contract build --package <name>`.

The `wasm32v1-none` Rust target must be installed (`rustup target add wasm32v1-none`). Rust 1.84 or newer is required for that target.

## Test

Host tests run with the normal Cargo test harness (not on-chain):

```sh
cargo test
```

A single crate: `cargo test -p <name>`.

## Deploy and invoke (testnet only)

After a successful build:

```sh
stellar contract deploy \
  --wasm target/wasm32v1-none/release/<name>.wasm \
  --source-account <identity> \
  --network testnet \
  --alias <alias>

stellar contract invoke \
  --id <alias> \
  --network testnet \
  --source-account <identity> \
  -- <function> --args...
```

`stellar contract invoke --id <id> -- -h` prints the generated CLI for the deployed contract.

## Further reading

- https://developers.stellar.org/docs/build/smart-contracts/overview
- https://github.com/stellar/soroban-examples
