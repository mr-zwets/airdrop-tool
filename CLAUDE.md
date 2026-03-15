# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Bitcoin Cash (BCH) CashTokens airdrop tool. Airdrops fungible tokens to NFT holders by querying on-chain NFT ownership via Chaingraph (a BCH GraphQL indexer) and sending tokens using mainnet-js.

## Commands

- **Run airdrop:** `pnpm airdrop` (executes `tsx airdrop.ts`)
- **Typecheck:** `pnpm typecheck` (runs `tsc --noEmit`)
- **Install deps:** `pnpm install`

There are no tests or linter configured.

## Architecture

Two source files, both top-level TypeScript (ESM, run directly via `tsx`):

- **`airdrop.ts`** — Entry point. Loads wallet from `.env` seed phrase via mainnet-js, fetches NFT holder addresses, aggregates NFT counts per address, then sends fungible tokens proportionally (one tx per recipient). Contains a `airdropToTapswap` boolean flag to include/exclude P2SH (TapSwap contract) addresses.
- **`queryChainGraph.ts`** — Chaingraph GraphQL queries using `chaingraph-ts`. Two exports:
  - `queryNftAddresses(tokenId, offset)` — returns unspent NFT outputs for a token category (limited to 5000 results by Chaingraph)
  - `getTapSwapOrigin(txid)` — traces a TapSwap P2SH UTXO back to its original owner by following the input chain

## Key Dependencies

- `mainnet-js` — BCH wallet operations (seed import, balance checks, token sends)
- `chaingraph-ts` — typed GraphQL client for Chaingraph BCH indexer
- `@bitauth/libauth` — locking bytecode to CashAddress conversion
- `dotenv` — loads `.env` config

## Configuration

All runtime config is in `.env` (seedphrase, derivation path, fungible token ID, NFT token ID, airdrop amount per NFT).
