# Solana Ecosystem Report

> Generated 2026-11-30T11:33:26Z - heliostat 0.1.0 - 6/8 sources ok - refreshes every 15 min

## Anomalies

- 🔴 **ALERT**: delinquent stake is 31.8 standard deviations above its recent mean (0.48 vs 0.0357143)
- 🟡 **WARNING**: data source 'solana_com' failed this run

**Recently seen**

- 2026-11-29T12:16Z data source 'solana_com' failed this run
- 2026-11-29T20:45Z data source 'solana_com' failed this run
- 2026-11-30T02:13Z data source 'solana_com' failed this run
- 2026-11-30T11:33Z delinquent stake is 31.8 standard deviations above its recent mean (0.48 vs 0.0357143)
- 2026-11-30T11:33Z data source 'solana_com' failed this run

## Network

| Metric | Value |
|---|---|
| Health | healthy |
| True TPS (non-vote) | 1,285 |
| Total TPS (incl. votes) | 1,285 |
| Peak true TPS (30 min) | 1,674 |
| Mean slot time | 0.214 s |
| Slot | 475,746,528 |
| Block height | 453,758,756 |
| Epoch | 1101 - 26.51% complete, ~18.9 h remaining |

## Validators

| Metric | Value |
|---|---|
| Active validators | 646 |
| Delinquent | 27 (0.48% of stake) |
| Consensus stall buffer | 1.4% of the 33.3% halt threshold consumed |
| Total stake | 424,590,317 SOL |
| Nakamoto coefficient | 17 |
| Top-10 stake share | 25.2% |
| Top-20 stake share | 36.4% |
| Client stake split | agave 98.8% / firedancer 0.7% / unknown 0.5% |
| Stake-weighted commission | 26.14% |

**Top validators by stake**

| # | Vote account | Stake | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i..uBtk` | 17,113,555 SOL | 4.05% | 0% |
| 2 | `CcaH..oTN1` | 15,968,005 SOL | 3.78% | 7% |
| 3 | `3N7s..iD5g` | 12,444,055 SOL | 2.95% | 0% |
| 4 | `8Gbw..F8iD` | 10,242,632 SOL | 2.42% | 0% |
| 5 | `51JB..UNAm` | 9,942,748 SOL | 2.35% | 10% |
| 6 | `Catz..Diqb` | 9,665,748 SOL | 2.29% | 5% |
| 7 | `26pV..3dJx` | 9,227,821 SOL | 2.18% | 7% |
| 8 | `9QU2..29mF` | 8,053,542 SOL | 1.91% | 7% |
| 9 | `Dumi..Zk4a` | 6,974,931 SOL | 1.65% | 0% |
| 10 | `CvSb..wycB` | 6,742,340 SOL | 1.60% | 5% |

## Economy

| Metric | Value |
|---|---|
| SOL price | $71.48 (+2.2% 24h, -0.9% 7d) |
| Price sources | cross-checked, 0.180% apart |
| Market cap | $42.35B |
| TVL | $4.60B (+1.2% 24h) |
| Stablecoin supply | $12.57B |
| DEX volume (24h) | $892.13M |
| REV (24h) | $386.0K (network fees $304.8K + Jito tips $81.2K) |
| App fees (24h) | $5.79M |
| Median fee (user txs) | – lamports |
| Circulating supply | 592,540,591 SOL |

## Ecosystem Growth

| Metric | Value |
|---|---|
| Tokenized assets (RWA) on Solana | $529.21M across 11 protocols |
| Daily active addresses | available via optional DUNE_API_KEY |

**Largest tokenized-asset protocols**

- OnRe: $292.52M
- Huma: $227.51M
- International Stable Currency: $2.37M
- Mansory: $2.29M
- Exceed Finance exUSDC: $1.89M

## News & Upgrades


**Solana Status**

- [mb-020624](https://status.solana.com/incidents/n5kcgs8dl9pj) - 2024-02-06
- [Cluster Instability](https://status.solana.com/incidents/ymr0gyj9xqyz) - 2023-02-26
- [Public Endpoints and Explorer offline](https://status.solana.com/incidents/mf9plxrkjhnk) - 2023-01-08

**Agave Releases**

- [Release v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) - 2026-11-27
- [Release v4.4.2](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) - 2026-11-27
- [Release v4.5.0-rc.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.0) - 2026-11-26

**Firedancer Releases**

- [Firedancer Mainnet Release v26.11.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.1) - 2026-11-25
- [Firedancer Testnet Release v26.11.0](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.0) - 2026-11-11
- [Firedancer Mainnet Release v26.10.8](https://github.com/firedancer-io/firedancer/releases/tag/v26.10.8) - 2026-11-11

**SIMD Activity**

- [SIMD-0579: Keccak-p1600 syscall (#579)](https://github.com/solana-foundation/solana-improvement-documents/commit/7a56bc9241056930caa2312bf0c8790a6799bccf) - 2026-11-27
- [Withdraw SIMD-0506 (#738)](https://github.com/solana-foundation/solana-improvement-documents/commit/1536c3eceda1779de191453246f939e53d8d7c94) - 2026-11-26
- [100M CUs Pt2 (#698)](https://github.com/solana-foundation/solana-improvement-documents/commit/e4d2b0e1c035385a65a96b3875e5b92af5df868e) - 2026-11-25

## Data Sources

| Source | Status | Fetched |
|---|---|---|
| network | ok | 2026-11-30T11:33:14Z |
| validators | ok | 2026-11-30T11:33:24Z |
| supply | ok | 2026-11-30T11:33:26Z |
| defillama | ok | 2026-11-30T11:33:12Z |
| price | ok | 2026-11-30T11:33:10Z |
| news | ok | 2026-11-30T11:33:16Z |
| solana_com | failed: HTTP 429 (https://solana.com/data) | 2026-11-30T11:33:14Z |
| dune | off (optional) | 2026-11-30T11:33:10Z |

_On-chain data served by `https://api.mainnet-beta.solana.com`._
