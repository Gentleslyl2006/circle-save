# Circle Save

A rotating savings circle on Stellar. Members contribute each round and one member receives the pot. Open source, testnet only.

The `circle` contract is written in Rust and compiled to WASM for deployment on Stellar; the `web` app connects to it via the Stellar SDK, with Smart Account Kit passkeys and OpenZeppelin Relayer fee sponsorship.

## Repository layout

```
.
├── contracts/
│   └── circle/          # Soroban smart contract (Rust)
│       ├── src/
│       │   ├── lib.rs
│       │   └── test.rs
│       ├── Cargo.toml
│       └── Makefile
├── web/                 # Next.js 16 frontend (TypeScript + Tailwind)
│   ├── src/app/
│   ├── package.json
│   └── …
├── Cargo.toml           # Rust workspace
└── README.md
```

## Prerequisites

| Tool | Version |
|---|---|
| Rust | stable (with `wasm32v1-none` target) |
| [Stellar CLI](https://developers.stellar.org/docs/build/smart-contracts/getting-started/setup) | latest |
| Node.js | 18 + |

Install the WASM target once:

```bash
rustup target add wasm32v1-none
```

## Smart contract

```bash
# build
cd contracts/circle
make build          # outputs target/wasm32v1-none/release/circle.wasm

# test
make test

# format
make fmt
```

## Frontend

```bash
cd web
npm install
npm run dev         # http://localhost:3000
```

## Environment variables

Copy `web/.env.example` to `web/.env.local` (file not committed) and fill in the required values before running the frontend.

## License

[MIT](LICENSE)
