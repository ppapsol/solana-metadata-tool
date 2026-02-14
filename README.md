# Solana Metadata Tool

Rust CLI tool to create/update Metaplex token metadata for SPL tokens.

## What it does
- Creates token metadata (name, symbol, URI)
- Updates metadata authority (optional)
- Can make metadata immutable (optional)

## Requirements
- Rust toolchain
- Solana CLI configured
- RPC URL (devnet or mainnet)

## Run
1) Set config values (mint, uri, authorities)
2) Run:
```bash
cargo run --release
```

## Notes
- Never commit private keys or real .env files.
