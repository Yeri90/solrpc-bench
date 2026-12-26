# SolRPC Bench & Priority Fee Studio

**Zero-dependency browser-side Solana RPC capability benchmark, live 150-slot `ComputeBudget` priority-fee calculator, and read-only SPL / Token-2022 ATA rent recovery scanner.**

- **Live Demo (GitHub Pages):** https://yeri90.github.io/solrpc-bench/
- **Program:** Built during **Superteam Vietnam — Build Station: Winter Challenge** (`Developer Tooling Track` & `Race Updates`).

## Why I Built This (The Real Frontend Roadblock)

When shipping zero-backend Solana utilities on static hosts (GitHub Pages / Vercel), many builders default to `https://api.mainnet-beta.solana.com`—only to hit `HTTP 403 Forbidden` as soon as a browser sends an `Origin` header.

Worse, switching to a CORS-enabled public endpoint such as `https://solana-rpc.publicnode.com` introduces a subtle **method-level split**:
- Lightweight state & telemetry calls (`getSlot`, `getBalance`, `getRecentPerformanceSamples`, `getRecentPrioritizationFees`, `getSignaturesForAddress`) return **`200 OK` (`CORS: *`)**.
- Heavy secondary-index scans (`getTokenAccountsByOwner`, `getProgramAccounts`) return **`HTTP 403 Forbidden`** on free public Mainnet nodes, whereas `https://api.devnet.solana.com` and dedicated RPCs (Helius, FluxRPC, or a local Lantern node) serve them cleanly.

If a Solana dApp couples fee estimation and token-account scanning to a single public RPC URL, the entire UI silently breaks.

## Key Features

1. **Browser-Origin RPC Capability Matrix:** Probes `getSlot`, `getRecentPrioritizationFees`, and `getTokenAccountsByOwner` in parallel directly from the user's browser across PublicNode Mainnet, Solana Official Mainnet, Solana Devnet, plus any custom Helius / FluxRPC / local Lantern (`http://127.0.0.1:8899`) endpoint.
2. **Live 150-Slot `ComputeBudgetProgram` Estimator:** Computes `p25 / p50 / p75 / p95` micro-lamport percentiles from live Mainnet prioritization fees and generates ready-to-paste `@solana/web3.js` `setComputeUnitLimit` + `setComputeUnitPrice` instructions.
3. **Read-Only SPL & Token-2022 Rent Auditor:** Scans both `TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA` and `TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb` accounts without requiring wallet connection or private keys, highlighting empty ATAs (`~0.00203928 SOL` reclaimable rent each).

## Running Locally

Zero build step or npm packages required (`< 20 KB` single HTML/JS bundle):

```bash
python -m http.server 8080
```
