# Provider onboarding: rent out your SHA-256d miner

[Home](../README.md) · [Deutsch](../README.de.md) · [Apply](https://mininghashrent.de/en/rent-hashrate)

## Before listing

- Verify that your ASIC firmware supports compatible SHA-256d Stratum pool settings and stable operation.
- Know the actual hashrate, wattage, electricity rate, cooling and network reliability. Use measured values, not just manufacturer estimates.
- Apply for a verified provider account. Keep personal proof and payment details in the official account workflow, not GitHub.

## Configure a rig

1. Sign in, complete provider onboarding and add the rig.
2. Enter accurate advertised hashrate, availability and rental rate. Follow the individual URL/port and worker configuration supplied in the rig dashboard. Every rig may have its own ingress endpoint; never reuse another provider's credentials.
3. Specify your chosen compatible fallback pool. When the rig is not serving a paid rental, fallback mining goes to your configured destination. Keep the primary and fallback wallet/worker identities correct.
4. Confirm the rig is connected and shares are accepted. Submit for verification/approval.
5. During a paid rental, monitor delivery and avoid intentional pool changes or outages. At the end, verify that your fallback has resumed.

## Price for actual costs

Electricity cost per hour = measured kilowatts × your price per kWh.

A simple break-even rental-rate model is:

`minimum gross hourly price = (electricity + allocated hardware/cooling/network/maintenance costs per hour) / (1 - applicable seller fee)`

For example, 1 kW at €0.35/kWh costs €0.35/hour for electricity alone. At a 2% seller commission, gross revenue would need to exceed roughly €0.357/hour just to cover that electricity, before any other costs. This is illustrative, not a recommendation or guarantee of bookings. Idle time, taxes, hardware depreciation and pool income also affect real profitability.

## Founding Miners

The first 50 newly verified external business providers after the campaign begins receive the 90-day promotional seller rate and new-rig listing/verification fee waiver described in the [official provider page](https://mininghashrent.de/en/rent-hashrate). Standard seller verification remains required. One place per business; normal fees apply after expiry.

## Troubleshooting

- **No accepted shares:** check endpoint, protocol, port, miner time, firmware and worker syntax.
- **Offline:** check power, device status, network and local firewall. Do not expose your miner management UI to the internet.
- **Fallback not resumed:** compare the configured fallback with your pool's public instructions and consult platform support.
- **Hashrate differs:** pool-side hashrate estimates depend on submitted share difficulty and observation window; allow sufficient measurement time.

[Current pricing](https://mininghashrent.de/en/fees) · [Seller terms](https://mininghashrent.de/en/supplier-terms)
