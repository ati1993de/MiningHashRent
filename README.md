# MiningHashRent — SHA-256d ASIC Hashrate Marketplace

[![MiningHashRent – rent and offer SHA-256d ASIC hashrate](https://mininghashrent.de/img/mhr-grid-og-en.jpg)](https://mininghashrent.de/en)

**Your miner. Your pool. Your choice.** Rent real SHA-256d ASIC hashrate for Bitcoin (BTC), Bitcoin Cash (BCH), VargaMesh (VMESH) and compatible coins, or list your own compatible mining hardware.

[**Open marketplace**](https://mininghashrent.de/en/marketplace) · [**Become a provider**](https://mininghashrent.de/en/rent-hashrate) · [**Deutsch**](README.de.md) · [Français](https://mininghashrent.de/fr) · [Magyar](https://mininghashrent.de/hu)

> This is the official public documentation for the hosted service at **[mininghashrent.de](https://mininghashrent.de)**. It is not the marketplace backend, an investment product, or an offer of guaranteed returns.

## Founding Miners — first 50 approved providers

**0% seller commission for 90 days**, plus free rig listing and verification fees for new rigs during the eligible period. The campaign is for the first 50 newly approved, verified external business providers after launch (31 December 2026), one place per provider/business. The period starts at provider approval. Existing reservations, buyer fees and separately paid extras are unaffected. Normal fees apply after the 90 days; standard provider and rig verification still applies.

Check the live availability and conditions on the [provider page](https://mininghashrent.de/en/rent-hashrate). There is no guarantee of rental demand or profit.

## Why MiningHashRent?

| Feature | What it means |
|---|---|
| Open pool choice | Select a compatible public SHA-256d Stratum pool, or use a preset |
| Flexible rentals | From 5 hours, subject to each rig's minimum and availability |
| Personal fallback | Providers mine to their own configured pool outside paid rentals |
| Live delivery metrics | Follow hashrate, accepted/rejected shares, connection and remaining rental time |
| Rental time protection | Detected offline rig time does not consume purchased connection-time credit; rentals resume after reconnect |
| MAX / MassRent | Combine compatible rigs; each rig has its own time balance |
| Payment | Available checkout methods include PayPal, VMESH and Ethereum ERC-20 USDT where offered |

## For hardware owners — start here

Compatible SHA-256d ASICs, including suitable Antminer, WhatsMiner, Bitaxe, NerdAxe and Lucky Miner models, may be offered subject to the actual firmware, Stratum protocol compatibility, verification and listing requirements.

1. [Register or sign in](https://mininghashrent.de/en/rent-hashrate) (passwordless account flow).
2. Apply as a provider and complete verification.
3. Add a rig, its measured hashrate, rental price and availability.
4. Configure your **individual Stratum endpoint and credentials shown in your provider dashboard**. Set a compatible personal fallback pool.
5. Check connectivity and stable accepted shares; submit the rig for review.
6. Monitor completed rentals and settlements from your account. Set rates with electricity, hardware and operating costs in mind.

[Full provider introduction](docs/providers.md) · [Live fees](https://mininghashrent.de/en/fees)

## For renters — start here

1. Compare available rigs on the [marketplace](https://mininghashrent.de/en/marketplace).
2. Select your rental duration, compatible target pool, public reward address/worker and the pool password (if required).
3. Review the total price, availability and pool rules before paying.
4. After the order is confirmed, follow delivery and accepted shares in your account.

Never enter a wallet seed phrase or private key. Cryptocurrency payment addresses and exact payment amounts must be taken from your current official checkout, not a chat message or a static README.

[Complete rental guide](docs/renters.md) · [Mining pool directory](https://mininghashrent.de/en/mining-pools)

### Example public mining-pool endpoints

| Target | Stratum host:port | Reward policy |
|---|---|---|
| BTC | `mininghashpool.com:4661` | BTC SOLO |
| BCH | `mininghashpool.com:4662` | BCH SOLO |
| VMESH | `mininghashpool.com:4663` | VMESH SOLO |

These are **target pools**, not rig-provider ingress credentials. Visit [MiningHashPool](https://mininghashpool.com/) for the actual pool rules, wallet formats and worker examples. The [live pool directory](https://mininghashrent.de/en/mining-pools) contains additional direct and merged mining presets. Always verify compatibility and reward routing, including merged-mining terms, at the pool.

## Fees and risk

- Standard seller commission: **2%**; standard single-rental buyer commission: **3%** (minimum charge applies).
- MassRent buyer commission: **4%** (minimum charge applies). Seller PRO and Founding Miners may have different eligibility and seller rates.
- See [current fees](https://mininghashrent.de/en/fees), [seller terms](https://mininghashrent.de/en/supplier-terms) and [mining risk notice](https://mininghashrent.de/en/mining-risk) for authoritative details. Final checkout terms prevail.

Mining outcomes vary. A rental buys computing capacity, not coins, guaranteed payouts, or a block. SOLO mining can yield no block; all rental costs can be lost. Electricity and hardware costs may exceed seller income.

## Learn more

- [Bitcoin SHA-256d mining guide](https://mininghashrent.de/en/mining-guide/bitcoin)
- [Bitcoin Cash mining guide](https://mininghashrent.de/en/mining-guide/bitcoin-cash)
- [VargaMesh mining guide](https://mininghashrent.de/en/mining-guide/vargamesh)
- [Rental uptime protection](https://mininghashrent.de/en/mining-rental-uptime)
- [MiningHashPool](https://github.com/ati1993de/MiningHashPool) — pool documentation and desktop client
- [VargaTech PoolPilot](https://github.com/ati1993de/VargaTech-PoolPilot) — independent local miner monitoring and configuration tooling
- [VargaMesh](https://vargamesh.com/) — VMESH project

## Support & documentation

Operated by Varga-Tech — Attila Varga, Göttingen, Germany. Public contact and legal details: [Impressum](https://mininghashrent.de/impressum).

Documentation feedback is welcome via GitHub Issues. For account, booking, billing, payment or private security matters, use the official site's contact channels; never publish credentials, wallet secrets or customer data. This repository contains public documentation only; the hosted backend and internal systems are proprietary.

*Published December 2026. Fees, campaign availability, supported pools and methods may change; verify on the official website.*
