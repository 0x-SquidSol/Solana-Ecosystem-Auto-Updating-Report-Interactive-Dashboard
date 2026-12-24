# Solana Ecosystem Report

> Generated 2026-12-24T20:21:35Z - heliostat 0.1.0 - 6/8 sources ok - refreshes every 15 min

## Anomalies

- 🔴 **ALERT**: delinquent stake is 6.7 standard deviations above its recent mean (0.28 vs 0.0469444)
- 🟡 **WARNING**: data source 'solana_com' failed this run

**Recently seen**

- 2026-12-24T01:00Z data source 'solana_com' failed this run
- 2026-12-24T07:06Z data source 'solana_com' failed this run
- 2026-12-24T14:48Z data source 'solana_com' failed this run
- 2026-12-24T20:21Z delinquent stake is 6.7 standard deviations above its recent mean (0.28 vs 0.0469444)
- 2026-12-24T20:21Z data source 'solana_com' failed this run

## Network

| Metric | Value |
|---|---|
| Health | healthy |
| True TPS (non-vote) | 1,719 |
| Total TPS (incl. votes) | 1,719 |
| Peak true TPS (30 min) | 2,315 |
| Mean slot time | 0.216 s |
| Slot | 485,528,842 |
| Block height | 463,529,538 |
| Epoch | 1123 - 90.94% complete, ~2.3 h remaining |

## Validators

| Metric | Value |
|---|---|
| Active validators | 640 |
| Delinquent | 50 (0.28% of stake) |
| Consensus stall buffer | 0.8% of the 33.3% halt threshold consumed |
| Total stake | 416,202,155 SOL |
| Nakamoto coefficient | 18 |
| Top-10 stake share | 25.1% |
| Top-20 stake share | 36.1% |
| Client stake split | agave 99.4% / firedancer 0.6% |
| Stake-weighted commission | 26.71% |

**Top validators by stake**

| # | Vote account | Stake | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH..oTN1` | 16,735,594 SOL | 4.03% | 7% |
| 2 | `he1i..uBtk` | 16,308,047 SOL | 3.93% | 0% |
| 3 | `3N7s..iD5g` | 11,091,278 SOL | 2.67% | 0% |
| 4 | `51JB..UNAm` | 10,473,619 SOL | 2.52% | 10% |
| 5 | `8Gbw..F8iD` | 9,878,026 SOL | 2.38% | 0% |
| 6 | `26pV..3dJx` | 9,256,039 SOL | 2.23% | 7% |
| 7 | `Catz..Diqb` | 8,923,483 SOL | 2.15% | 5% |
| 8 | `9QU2..29mF` | 8,127,460 SOL | 1.96% | 7% |
| 9 | `Dumi..Zk4a` | 6,950,412 SOL | 1.67% | 0% |
| 10 | `DdCN..v28m` | 6,576,669 SOL | 1.58% | 5% |

## Economy

| Metric | Value |
|---|---|
| SOL price | $59.87 (+1.0% 24h, +3.3% 7d) |
| Price sources | cross-checked, 0.074% apart |
| Market cap | $35.71B |
| TVL | $4.07B (+1.1% 24h) |
| Stablecoin supply | $12.50B |
| DEX volume (24h) | $1.24B |
| REV (24h) | $387.4K (network fees $310.7K + Jito tips $76.7K) |
| App fees (24h) | $6.40M |
| Median fee (user txs) | – lamports |
| Circulating supply | 596,527,406 SOL |

## Ecosystem Growth

| Metric | Value |
|---|---|
| Tokenized assets (RWA) on Solana | $312.89M across 10 protocols |
| Daily active addresses | available via optional DUNE_API_KEY |

**Largest tokenized-asset protocols**

- Huma: $276.13M
- Ethena USDtb: $30.29M
- Exceed Finance exUSDC: $2.46M
- Mansory: $2.26M
- Byzanlink RWA Markets: $964.7K

## News & Upgrades


**Solana Status**

- [mb-020624](https://status.solana.com/incidents/n5kcgs8dl9pj) - 2024-02-06
- [Cluster Instability](https://status.solana.com/incidents/ymr0gyj9xqyz) - 2023-02-26
- [Public Endpoints and Explorer offline](https://status.solana.com/incidents/mf9plxrkjhnk) - 2023-01-08

**Agave Releases**

- [Release v5.0.0-beta.0](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-beta.0) - 2026-12-23
- [Release v4.5.2](https://github.com/anza-xyz/agave/releases/tag/v4.5.2) - 2026-12-23
- [Release v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) - 2026-12-23

**Firedancer Releases**

- [Firedancer Testnet Release v26.12.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.1) - 2026-12-22
- [Firedancer Mainnet Release v26.11.5](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.5) - 2026-12-22
- [Firedancer Testnet Release v26.12.0](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.0) - 2026-12-16

**SIMD Activity**

- [Clarify v5 commission selection in SIMD-0676 (#790)](https://github.com/solana-foundation/solana-improvement-documents/commit/eeeeb966deb9169b19a81cb03368b981b8d1cb31) - 2026-12-23
- [SIMD 0772: Post Quantum Consensus Safety (#772)](https://github.com/solana-foundation/solana-improvement-documents/commit/22a89cbdb526db9f08ec05e5cc3f813ade5e5568) - 2026-12-23
- [SIMD-0674: Validator Location Registration (#674)](https://github.com/solana-foundation/solana-improvement-documents/commit/2a456ae23ad34c6e5855b9548a8646a3af6ea822) - 2026-12-23

## Data Sources

| Source | Status | Fetched |
|---|---|---|
| network | ok | 2026-12-24T20:21:24Z |
| validators | ok | 2026-12-24T20:21:34Z |
| supply | ok | 2026-12-24T20:21:35Z |
| defillama | ok | 2026-12-24T20:21:31Z |
| price | ok | 2026-12-24T20:21:23Z |
| news | ok | 2026-12-24T20:21:28Z |
| solana_com | failed: HTTP 429 (https://solana.com/data) | 2026-12-24T20:21:26Z |
| dune | off (optional) | 2026-12-24T20:21:22Z |

_On-chain data served by `https://api.mainnet-beta.solana.com`._
