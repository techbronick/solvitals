# Solana Ecosystem Report

Generated 2026-12-05 01:58:36 UTC by SolVitals.

## Alerts

- [CRITICAL] **rwa_total_usd** — rwa_total_usd is 10.4 sigma below its 288-point mean
- [WARNING] **delinquent_pct** — delinquent_pct is 5.05 (elevated above 5.0)
- [WARNING] **tps_non_vote** — tps_non_vote is 2.3 sigma above its 288-point mean
- [WARNING] **price_usd** — price_usd is 2.6 sigma below its 288-point mean
- [WARNING] **tvl_usd** — tvl_usd is 2.5 sigma below its 288-point mean
- [WARNING] **stablecoins_usd** — stablecoins_usd is 2.5 sigma below its 288-point mean

## Network Performance

| Metric | Value |
| --- | --- |
| Non-vote TPS | 3,012.27 |
| Total TPS (incl. votes) | 3,012.27 |
| Vote share of transactions | 0.00% |
| Average slot time | 0.2132 s |
| Current slot | 477,600,387 |
| Block height | 455,610,683 |

_Non-vote TPS is the figure that reflects user activity; consensus votes are transactions on Solana and inflate the raw count._

## Epoch

Epoch **1105** — 55.65% complete (`###########.........`), ~11.4 hours remaining.

Slot 240,387 of 432,000. Lifetime transaction count: 569,774,366,271.

## Transaction costs and slot timing

| Metric | Value |
| --- | --- |
| Median priority fee | 0 micro-lamports/CU |
| 75th percentile | 0 |
| 95th percentile | 0 |
| Slots needing no priority fee | 100.0% |
| Median total fee (200k CU, 1 sig) | 5e-06 SOL |
| Measured slot time (`getBlockTime`) | 0.2144 s |
| Deviation from 0.4s target | -46.4% |

_Priority fees are per compute unit in micro-lamports. Median total assumes a 200k CU transaction with one signature._

### Watched account

`TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA` (SPL Token program) — balance 0.2402 SOL, 10 recent signatures, 1 with errors.

## Validators

| Metric | Value |
| --- | --- |
| Active validators | 639 |
| Delinquent validators | 34 (5.05%) |
| Stake held by delinquents | 277,559 SOL (0.066%) |
| Total active stake | 420,103,658 SOL |
| Nakamoto coefficient | 18 |
| Median commission | 5% |
| Zero-commission validators | 209 |

_The Nakamoto coefficient is the number of validators that would need to collude to control 33% of stake and halt consensus. Higher is more decentralised._

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
| --- | --- | --- | --- | --- |
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,534,505 | 3.936% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 15,961,737 | 3.799% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,618,887 | 2.766% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,148,858 | 2.416% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 9,955,170 | 2.37% | 10% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,122,522 | 2.171% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,883,102 | 2.115% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,082,522 | 1.924% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,725 | 1.655% | 0% |
| 10 | `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` | 6,473,754 | 1.541% | 5% |

## Economics

| Metric | Value |
| --- | --- |
| SOL price | $54.96 (down 20.13%) |
| Market cap | $32.61B |
| DeFi TVL | $3.99B |
| TVL rank across chains | 2 |
| DEX volume (24h) | $2.37B (down 6.48%) |
| Stablecoin supply | $12.04B |

### Real Economic Value (REV)

| Component | 24h |
| --- | --- |
| **REV (total)** | **$688.02K** |
| Network fees | $440.98K |
| MEV tips (out-of-protocol) | $247.04K (35.91% of REV) |
| Annualised REV run-rate | $251.13M |

_REV is what the **network** captures. It is a different and much smaller figure than fees earned by applications built on Solana, which follow separately -- conflating the two overstates REV by more than 10x._

| MEV source | Tips (24h) |
| --- | --- |
| Jito MEV Tips | $221.10K |
| Harmonic | $24.20K |
| bloXroute | $1.74K |

### Application fees (distinct from REV)

Fees earned by the 409 applications built on Solana -- DEXes, launchpads, wallets and bots. Economically interesting, but not network revenue.

| Window | Application fees |
| --- | --- |
| 24 hours | $8.32M (down 22.19%) |
| 7 days | $48.25M |
| 30 days | $238.46M |

| Top fee-earning app | Fees (24h) |
| --- | --- |
| Jupiter Perpetual Exchange | $1.54M |
| PumpSwap | $1.16M |
| pump.fun | $929.96K |
| Meteora DLMM | $536.45K |
| Solana | $440.98K |

## Tokenized assets

| Metric | Value |
| --- | --- |
| Total tokenized RWA | $246.86M |
| Tokenized equities | $0 (0.0% of RWA) |
| RWA protocols on Solana | 10 |

### Largest tokenized-asset protocols

| Protocol | Value | Category |
| --- | --- | --- |
| Huma | $237.94M | RWA |
| International Stable Currency | $2.40M | RWA |
| Mansory | $2.10M | RWA |
| Exceed Finance exUSDC | $1.89M | RWA |
| Byzanlink RWA Markets | $961.97K | RWA |
| KAIO | $774.74K | RWA |
| Solayer USD | $637.55K | RWA |
| Credible Finance | $139.24K | RWA |
| TruCore | $11.18K | RWA |
| Credix | $1 | RWA |

### Top DEXes by 24h volume

| DEX | Volume (24h) |
| --- | --- |
| Orca DEX | $561.33M |
| BisonFi | $347.22M |
| Meteora DLMM | $257.80M |
| PumpSwap | $182.15M |
| Scorch | $155.33M |

## Supply

Circulating 593,002,500 SOL of 638,710,393 total (92.84%).

## Ecosystem growth (solana.com/data)

| Metric | Value | As of | Provider |
| --- | --- | --- | --- |
| Active Addresses | 595,926 | 2026-10-27 | Dune |
| Fee Payers | 2,808,485 | 2026-10-27 | Dune |
| Transaction Count (Total) | 153,892,595 | 2026-10-27 | Dune |
| Non Vote Transaction Count (Success) | 98,521,442 | 2026-10-27 | Dune |
| Non Vote Transaction Count (Failed) | 55,371,153 | 2026-10-27 | Dune |
| DEX Volume | $1.26B | 2026-10-27 | Dune |
| DEX Traders | 664,932 | 2026-10-27 | Dune |
| Transfer Volume | $16.02B | 2026-10-26 | Dune |
| Total Stake | 437,449,844 | 2026-10-27 | Solscan |
| Validator Count | 661 | 2026-10-28 | Stakewiz |
| Top 3 ASN Share | 45.36 | 2026-10-28 | Stakewiz |

_Daily active addresses are deduplicated across the full day by the provider — distinct from the live block sample below, which measures current activity._

### Where providers disagree

The same metric is published by multiple providers with different methodologies. Divergences above threshold on the same day:

| Metric | Date | Spread | Provider readings |
| --- | --- | --- | --- |
| Active Addresses | 2026-10-27 | 96.4% | Dune: 595,926, Goldsky: 752,104, Top Ledger: 382,914 |
| Fee Payers | 2026-10-27 | 16.4% | Dune: 2,808,485, Top Ledger: 2,412,498 |

## Announcements from key accounts

- **@solana** — https://t.co/N4Gy2XARBX [(link)](https://x.com/solana/status/2128768770751725865)
- **@solana** — Watch full interview with @RealVision https://t.co/YAmczZ1Zbn [(link)](https://x.com/solana/status/2128718396498022599)
- **@solana** — Want to know what it’s like to attend your first Breakpoint? Listen to Chewie, Emma and Angela chat about their experiences. https://t.co/r2xpeH1Pvi [(link)](https://x.com/solana/status/2128554384200237341)
- **@solanalabs** — Cohort 6 applications close tomorrow • 3 months in NYC, from March 2027 • Hands-on support from Solana Labs • Meet top founders, investors and operators Alumni include @sanctumso, @MarinadeFinance, @solomon_labs, @clawpumptech, @chakra_ai … [(link)](https://x.com/solanalabs/status/2128527579959513501)
- **@solana** — NEW: Solana protocol developers will bring post-quantum asset security to Solana mainnet by March 31, 2027. Simply put: Assets on Solana are safe today against known attacks, and will be secured with post-quantum cryptography by the end of… [(link)](https://x.com/solana/status/2128392754850054634)
- **@solanalabs** — Join @incubator and spend 3 months in NYC building alongside the @solanalabs team. Hands-on support across dev, go-to-market, fundraising, and brand, and a front-row seat in the ecosystem. Deadline to apply for Cohort 6 is Friday, Dec 4 ht… [(link)](https://x.com/solanalabs/status/2127841913541693480)
- **@solanalabs** — Introducing @leapxyz, a Solana Labs Company. Built by the team behind Dialect and integrated with the best of the Solana ecosystem. Available now in early access 👇 [(link)](https://x.com/solanalabs/status/2118389929894084864)
- **@solanalabs** — Introducing Leap, the mobile trading app designed for high performance. A Solana Labs Company. Early access starts today. 🧵👇 https://t.co/5zaBE5nyOk [(link)](https://x.com/solanalabs/status/2118387847853908115)

_Announcements only; replies and retweets filtered. The endpoint rate-limits intermittently, so a failed account degrades this section alone and the cached copy is reused._

## Upcoming upgrades and protocol changes

| Metric | Value |
| --- | --- |
| Improvement proposals tracked | 151 |
| With an assigned feature gate | 35 |
| Gates live on mainnet | 23 |
| Gates awaiting mainnet | 12 |

### Proposals by status

| Status | Count |
| --- | --- |
| Activated | 79 |
| Review | 36 |
| Idea | 13 |
| Draft | 10 |
| Withdrawn | 6 |
| Accepted | 3 |
| Living | 2 |
| Implemented | 1 |
| Stagnant | 1 |

**Cluster versions:** mainnet `4.4.2` · testnet `4.5.0-rc.1` · devnet `4.5.0-rc.1`

_Clusters are running different versions, which is itself a rollout-in-progress signal._

### Named proposals

| SIMD | Title | Status | Feature gate |
| --- | --- | --- | --- |
| SIMD-0326 | Alpenglow | Review | no gate assigned yet |
| SIMD-0337 | Markers for Alpenglow Fast Leader Handover | Review | no gate assigned yet |
| SIMD-0357 | Alpenglow Validator Admission Ticket | Activated | no gate assigned yet |
| SIMD-0384 | Alpenglow migration | Review | mainnet: not created, testnet: not created, devnet: not created |
| SIMD-0525 | Reduce Slot Times | Activated | no gate assigned yet |

_A proposal with no feature gate has not reached the point of being switchable on any cluster. Alpenglow is at that stage today._

### Gated features not yet live on mainnet

| SIMD | Feature | Mainnet | Testnet | Devnet |
| --- | --- | --- | --- | --- |
| SIMD-0163 | `None` | not created | not created | not created |
| SIMD-0178 | `None` | not created | not created | not created |
| SIMD-0189 | `None` | not created | not created | not created |
| SIMD-0219 | `None` | not created | not created | not created |
| SIMD-0268 | `raise_cpi_nesting_limit_to_8` | not created | not created | not created |
| SIMD-0290 | `relax_fee_payer_constraint` | not created | not created | not created |
| SIMD-0384 | `None` | not created | not created | not created |
| SIMD-0387 | `None` | not created | not created | not created |
| SIMD-0406 | `None` | not created | not created | not created |
| SIMD-0430 | `None` | not created | not created | not created |
| SIMD-0529 | `enable_big_mod_exp_syscall` | not created | not created | not created |
| SIMD-0648 | `unbound_loader_v3_instruction_data` | not created | not created | not created |

## Ecosystem and community news

- **[Solana Breakpoint 2026 Adds Revolut Chair, Former Prime Minister, Former Chancellor and City Leaders to London Lineup](https://solana.com/news/breakpoint-london-lineup)**
  Breakpoint 2026 adds leaders from Revolut, Westminster, Zelle, DTCC, Mastercard, Backpack, and Bitwise to its London lineup.
- **[Solana Changelog: October 22, 2026](https://solana.com/news/solana-changelog-october-22-2026)**
  Agave v4.3.2 and Firedancer v26.10.4 arrive with new program SDKs and work on Alpenglow, validator I/O, gossip, and Transaction V1.
- **[Solana Changelog: October 16, 2026](https://solana.com/news/solana-changelog-october-16-2026)**
  Solana Web3.js v3.1 lands alongside Agave and Firedancer releases, plus updates on CU limits, Alpenglow, and validator performance.
- **[Geo-Aware Leader Schedule](https://solana.com/news/geo-aware-leader-schedule)**
  This study evaluates SIMD-0675, a geo-aware leader schedule for Solana. It reorders the stake-weighted random schedule so that consecutive leaders are geographically close, which cuts handoff latency. No validator’s num…
- **[More Breakpoint 2026 Speakers Confirmed for London](https://solana.com/news/breakpoint-2026-london-speakers-2)**
  Twelve more speakers join Breakpoint 2026 at Olympia London, taking the stage from 15–17 November across finance, trading and infrastructure.
- **[Payments on Solana: September 2026 in Five Stories](https://solana.com/news/payments-on-solana-september-2026-in-five-stories)**
  Payment Channels topped 1 million payments per second in testing as Solana stablecoin supply reached $17.3 billion and x402 share hit 76%.
- **[Breakpoint 2026: Booked Breakpoint? Let's Get You Prepped (Part 2)](https://solana.com/news/breakpoint-guide-part2)**
  Arrive at Breakpoint London 2026 ready for a 6,000-person event, with travel booked, devices secured, and your week mapped in advance.
- **[Solana Changelog: October 8, 2026](https://solana.com/news/solana-changelog-october-8-2026)**
  web3.js v3 is ready for general use, while Solana activates a feature gate to cut slot times from 250ms to 200ms after one epoch.

_Source: official Solana news feed (solana.com/news)._

## Sources

| Section | Source | Key required |
| --- | --- | --- |
| Performance, epoch, validators, supply, address sample | Solana JSON-RPC (mainnet-beta) | No |
| SOL price and market cap | CoinGecko public API | No |
| TVL, DEX volume, stablecoins, fees, tokenized assets | DeFiLlama public API | No |
| Daily active addresses, ecosystem growth (incl. Dune-computed) | solana.com/data | No |
| Ecosystem and community news | solana.com/news RSS | No |
| Upcoming upgrades | SIMD repo + Agave feature-set + live RPC | No |
| Announcements from key accounts | x.com syndication timeline | No |
