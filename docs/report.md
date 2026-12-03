# Solana Ecosystem Report

Generated 2026-12-03 21:30:21 UTC by SolVitals.

## Alerts

- [WARNING] **delinquent_pct** — delinquent_pct is 5.35 (elevated above 5.0)
- [WARNING] **tps_non_vote** — tps_non_vote is 2.6 sigma above its 288-point mean
- [WARNING] **stablecoins_usd** — stablecoins_usd is 2.7 sigma below its 288-point mean

## Network Performance

| Metric | Value |
| --- | --- |
| Non-vote TPS | 3,138.31 |
| Total TPS (incl. votes) | 3,138.31 |
| Vote share of transactions | 0.00% |
| Average slot time | 0.2128 s |
| Current slot | 477,122,395 |
| Block height | 455,133,221 |

_Non-vote TPS is the figure that reflects user activity; consensus votes are transactions on Solana and inflate the raw count._

## Epoch

Epoch **1104** — 45.0% complete (`#########...........`), ~14.2 hours remaining.

Slot 194,395 of 432,000. Lifetime transaction count: 569,557,728,371.

## Transaction costs and slot timing

| Metric | Value |
| --- | --- |
| Median priority fee | 0 micro-lamports/CU |
| 75th percentile | 0 |
| 95th percentile | 0 |
| Slots needing no priority fee | 100.0% |
| Median total fee (200k CU, 1 sig) | 5e-06 SOL |
| Measured slot time (`getBlockTime`) | 0.2146 s |
| Deviation from 0.4s target | -46.35% |

_Priority fees are per compute unit in micro-lamports. Median total assumes a 200k CU transaction with one signature._

### Watched account

`TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA` (SPL Token program) — balance 0.2402 SOL, 10 recent signatures, 4 with errors.

## Validators

| Metric | Value |
| --- | --- |
| Active validators | 637 |
| Delinquent validators | 36 (5.35%) |
| Stake held by delinquents | 713,484 SOL (0.169%) |
| Total active stake | 421,871,977 SOL |
| Nakamoto coefficient | 18 |
| Median commission | 5% |
| Zero-commission validators | 212 |

_The Nakamoto coefficient is the number of validators that would need to collude to control 33% of stake and halt consensus. Higher is more decentralised._

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
| --- | --- | --- | --- | --- |
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,786,177 | 3.979% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,323,681 | 3.869% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,610,276 | 2.752% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,147,349 | 2.405% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 9,942,453 | 2.357% | 10% |
| 6 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,623,623 | 2.281% | 5% |
| 7 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,125,958 | 2.163% | 7% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,081,405 | 1.916% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,320 | 1.647% | 0% |
| 10 | `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` | 6,745,202 | 1.599% | 5% |

## Economics

| Metric | Value |
| --- | --- |
| SOL price | $69.00 (down 4.37%) |
| Market cap | $40.91B |
| DeFi TVL | $4.44B |
| TVL rank across chains | 2 |
| DEX volume (24h) | $1.16B (down 11.46%) |
| Stablecoin supply | $11.93B |

### Real Economic Value (REV)

| Component | 24h |
| --- | --- |
| **REV (total)** | **$490.46K** |
| Network fees | $363.58K |
| MEV tips (out-of-protocol) | $126.88K (25.87% of REV) |
| Annualised REV run-rate | $179.02M |

_REV is what the **network** captures. It is a different and much smaller figure than fees earned by applications built on Solana, which follow separately -- conflating the two overstates REV by more than 10x._

| MEV source | Tips (24h) |
| --- | --- |
| Jito MEV Tips | $115.87K |
| Harmonic | $8.68K |
| bloXroute | $2.32K |

### Application fees (distinct from REV)

Fees earned by the 407 applications built on Solana -- DEXes, launchpads, wallets and bots. Economically interesting, but not network revenue.

| Window | Application fees |
| --- | --- |
| 24 hours | $7.21M (down 2.75%) |
| 7 days | $45.18M |
| 30 days | $246.43M |

| Top fee-earning app | Fees (24h) |
| --- | --- |
| PumpSwap | $1.45M |
| pump.fun | $1.03M |
| Meteora DLMM | $425.41K |
| Raydium AMM | $406.30K |
| Solana | $363.58K |

## Tokenized assets

| Metric | Value |
| --- | --- |
| Total tokenized RWA | $583.25M |
| Tokenized equities | $0 (0.0% of RWA) |
| RWA protocols on Solana | 11 |

### Largest tokenized-asset protocols

| Protocol | Value | Category |
| --- | --- | --- |
| OnRe | $291.45M | RWA |
| Huma | $282.72M | RWA |
| International Stable Currency | $2.42M | RWA |
| Mansory | $2.24M | RWA |
| Exceed Finance exUSDC | $1.89M | RWA |
| Byzanlink RWA Markets | $959.40K | RWA |
| KAIO | $774.49K | RWA |
| Solayer USD | $637.47K | RWA |
| Credible Finance | $139.25K | RWA |
| TruCore | $11.18K | RWA |

### Top DEXes by 24h volume

| DEX | Volume (24h) |
| --- | --- |
| Orca DEX | $420.40M |
| Raydium AMM | $244.05M |
| BisonFi | $148.25M |
| Meteora DLMM | $146.28M |
| Manifest Trade | $137.03M |

## Supply

Circulating 592,945,998 SOL of 638,649,973 total (92.84%).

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

- **@solana** — .@reflectmoney adds tranching to Kamino lending, starting with the Allez USDC vault Risk-adjusted yield on assets where you pick your own structure [(link)](https://x.com/solana/status/2128591485142540758)
- **@solana** — The Allez USDC vault on @kamino is now on Reflect. You deposit USDC, and the vault, curated by @AllezLabs, lends it to borrowers. On Reflect you choose your risk. Protected sits behind a buffer. Amplified is that buffer, and earns more for… [(link)](https://x.com/solana/status/2128577228770251038)
- **@solana** — nobody builds anything great entirely on their own 🫂 https://t.co/EDd3rlXMoI [(link)](https://x.com/solana/status/2128569301536006145)
- **@solanalabs** — Cohort 6 applications close tomorrow • 3 months in NYC, from March 2027 • Hands-on support from Solana Labs • Meet top founders, investors and operators Alumni include @sanctumso, @MarinadeFinance, @solomon_labs, @clawpumptech, @chakra_ai … [(link)](https://x.com/solanalabs/status/2128527579959513501)
- **@solana** — NEW: Solana protocol developers will bring post-quantum asset security to Solana mainnet by March 31, 2027. Simply put: Assets on Solana are safe today against known attacks, and will be secured with post-quantum cryptography by the end of… [(link)](https://x.com/solana/status/2128392754850054634)
- **@solanalabs** — Join @incubator and spend 3 months in NYC building alongside the @solanalabs team. Hands-on support across dev, go-to-market, fundraising, and brand, and a front-row seat in the ecosystem. Deadline to apply for Cohort 6 is Friday, Dec 4 ht… [(link)](https://x.com/solanalabs/status/2127841913541693480)
- **@solanalabs** — Introducing @leapxyz, a Solana Labs Company. Built by the team behind Dialect and integrated with the best of the Solana ecosystem. Available now in early access 👇 [(link)](https://x.com/solanalabs/status/2118389929894084864)
- **@solanalabs** — Introducing Leap, the mobile trading app designed for high performance. A Solana Labs Company. Early access starts today. 🧵👇 https://t.co/5zaBE5nyOk [(link)](https://x.com/solanalabs/status/2118387847853908115)

_Announcements only; replies and retweets filtered. The endpoint rate-limits intermittently, so a failed account degrades this section alone and the cached copy is reused._

## Upcoming upgrades and protocol changes

| Metric | Value |
| --- | --- |
| Improvement proposals tracked | 150 |
| With an assigned feature gate | 35 |
| Gates live on mainnet | 22 |
| Gates awaiting mainnet | 13 |

### Proposals by status

| Status | Count |
| --- | --- |
| Activated | 79 |
| Review | 35 |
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
| SIMD-0599 | `remove_inactive_stakes` | pending | active (slot 461,468,256) | active (slot 526,176,000) |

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
