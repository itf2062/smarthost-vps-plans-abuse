# SmartHost VPS Review: Is the $3.95 NVMe Plan Enough, What Happens If You Get Flagged for Abuse, and Which of the 8 Plans Actually Fits? (Prices, Renewal Gaps, Refund Rules)

SmartHost's cheapest KVM slice is **$3.95/mo** for 1 GB RAM, 10 GB NVMe and 1 TB of transfer, per the company's own pricing page read on 24 September 2026. That price comes with root access through SolusVM, a 30-day money-back window and a 99.99% uptime SLA. The part most write-ups skip: SmartHost's Trustpilot page carries complaints from June 2025 through October 2026 about spam-flagged accounts locked together with the billing login, plus prepaid credit that was refused a refund.

This review covers all eight plans on the site, the renewal pricing that isn't published anywhere, the abuse-and-refund pattern, and the 26 locations the company actually lists. If you only want the decision, it's in the next block.

> **Quick picks (prices from the pricing page, read 24 Sept 2026)**
> - Small Linux box for a staging site, a sandbox or a personal project: **$3.95/mo Ryzen NVMe VPS**, 1 GB RAM / 10 GB NVMe / 1 TB.
> - Bulk storage for backups or media: **$6.95/mo Storage VPS**, 1 TB HDD with 5 TB of transfer. This is the standout line in the range.
> - Windows test machine: **$7.95/mo**, 20 GB NVMe.
> - Whole machine, no noisy neighbours: **$69.95/mo** Xeon E3 dedicated.
>
> 👉 [Check the current plan list and pricing on SmartHost](https://www.smarthost.net/aff.php?aff=402)

## All eight SmartHost plans, side by side

Five VPS plans and three dedicated servers are listed. Everything bills monthly; nothing is advertised as annual-only.

| Plan | Core config | Transfer | Price | Order |
| --- | --- | --- | --- | --- |
| VPS – KVM – Linux – NVMe SSD – Ryzen | 1 GB RAM, 10 GB NVMe | 1 TB | $3.95/mo | [Order the Ryzen VPS](https://www.smarthost.net/aff.php?aff=402) |
| VPS – KVM – Linux – NVMe SSD – Block Storage | 1 GB RAM, 10 GB NVMe with a block-storage option | 1 TB | $3.95/mo | [Order the Block Storage VPS](https://www.smarthost.net/aff.php?aff=402) |
| VPS – KVM – Linux – Storage | 1 GB RAM, 1 TB HDD | 5 TB | $6.95/mo | [Order the Storage VPS](https://www.smarthost.net/aff.php?aff=402) |
| KVM NVMe SSD Resource Pool | Base plan, specs not published | Not published | $6.95/mo | [Order the Resource Pool](https://www.smarthost.net/aff.php?aff=402) |
| VPS – KVM – Windows – NVMe SSD | 1 GB RAM, 20 GB NVMe | 1 TB | $7.95/mo | [Order the Windows VPS](https://www.smarthost.net/aff.php?aff=402) |
| Xeon E3-1240v2 SSD (dedicated) | 4 vCPU, 16 GB RAM, 480 GB SSD | 10 TB | $69.95/mo | [Order the E3 server](https://www.smarthost.net/aff.php?aff=402) |
| Dual Xeon E5-2670 SSD (dedicated) | 16 vCPU, 128 GB RAM, 960 GB SSD (2×480) | 10 TB | $149.95/mo | [Order the dual E5 server](https://www.smarthost.net/aff.php?aff=402) |
| Ryzen 9900X NVMe SSD (dedicated) | 12 vCPU, 128 GB RAM, NVMe | 20 TB | $239.95/mo | [Order the Ryzen 9900X server](https://www.smarthost.net/aff.php?aff=402) |

Two notes on reading that table. Secondary write-ups quote slightly different dedicated-server specs (an E3-1270 instead of E3-1240v2, more RAM on the Ryzen box), so confirm CPU model and RAM ceiling on the order page before paying. And some affiliate posts still advertise $2.95 as the entry price. The pricing page read in September 2026 showed $3.95 as the floor, so treat $2.95 as an older figure.

## Nobody publishes a renewal price, and that changes the maths

None of the eight plans states what you pay after the first term. The CyclesPress plan audit from 24 September 2026 puts it at 0 of 8. SmartHost's terms of service back up the uncertainty in a blunter way: the company reserves the right to change prices at any time unless separately agreed, sends renewal notices three days before the charge, and runs every account on a prepaid basis, with a $5 fee added if payment is seven days late.

What that means practically: you can price month one and you cannot price month thirteen. A $3.95 VPS is cheap on the first invoice and unknown on the second. Before you hand over card details, open the checkout page and read the line that shows the recurring amount. If no recurring amount appears, assume the listed price applies only to the term you are buying.

The terms also say that cancelling a monthly-billed account does not refund payments already made. That sits awkwardly beside the advertised 30-day money-back guarantee, so get the refund terms confirmed in a ticket if the guarantee is the reason you're buying.

## The real risk: abuse flags, locked accounts and money that stays put

This is the section that should decide whether you buy. Between June 2025 and October 2026, several reviewers described the same sequence: service suspended for spam or abuse, the account locked so no ticket can be opened, and the remaining balance refused.

- **28 October 2026.** A buyer sent a few test emails to their own address while configuring the server. The VPS was suspended almost immediately and the account locked, leaving no route to support. In the PayPal dispute that followed, they say the company's written response called them a "dirty spammer" and kept the $8.95.
- **6 October 2026.** Two payment methods were accepted, building a $100+ balance. The refund request was refused. A remaining $70 was also refused, with the company saying it could only be spent on services.
- **11 February 2026.** A brand-new VPS that had never been logged into was blocked the same day for "spam abuse", with no evidence supplied.
- **20 June 2025.** A VPS closed without evidence, $7.50 of unused credit refused, and an abusive reply sent to the customer.

The counter-evidence is real too. On 25 August 2026 a customer praised a short-notice IP range change, saying support explained it honestly and worked late to finish it. Other July 2026 reviews describe clean IPs at low prices, fast ticket replies and seamless upgrades from a Storage VPS to a Ryzen dedicated box.

Read together, the pattern points at one specific hazard. SmartHost sells cheap IPs, and cheap IPs attract mailers and abusers, so abuse detection runs hot. If your workload touches outbound email, bulk requests, scraping or proxies, the false-positive cost is your entire account and balance, not just one VM. If your workload is a website, a build environment or a backup target, the complaints are less relevant to you.

Practical rules if you do buy:

1. Pay monthly. Prepaying a year to save a few percent puts a refundable amount in front of a company that reviewers say does not refund balances.
2. Use one payment method. Duplicate payment sources are what produced the $100+ balance in the October complaint.
3. Keep no credit on the account. Buy the term you need and nothing more.
4. Do not test mail configuration on a production IP without asking support first.

👉 [Compare the plans and start with a single month](https://www.smarthost.net/aff.php?aff=402)

## One more thing buried in the policy pages

SmartHost's published acceptable usage policy still contains clauses written for shared hosting: it references cPanel and a 40 GB "Enterprise Plan", caps CPU at 25% of the system for 90 seconds or 1% for five minutes, and bans "stand-alone, unattended server-side processes" along with IRC, BitTorrent and game servers. On a KVM VPS where you have root, a ban on unattended processes reads like leftover text from another product line, but it is on the site and it is the clause an abuse team would point at. If your plan involves a long-running daemon, a game server or anything peer-to-peer, ask support in writing which parts of the AUP apply to VPS plans before you order.

## Locations and measured performance

SmartHost lists **26 data centres across 3 countries**: 23 in the United States, plus Montreal and Toronto in Canada and Amsterdam in the Netherlands. The US list runs from the expected metros (Los Angeles, Seattle, Dallas, Chicago, Atlanta, Ashburn) to small towns like Flint, Taos, Ottoville and Port Edwards. Check the specific city rather than assuming a region.

A third-party availability check from Ashburn recorded 100% reachability across four probes, with a median time to first byte of 831 ms. Four probes is a small sample, so treat it as "the box answered every time", not as a latency benchmark.

The $6.95 Storage VPS is the odd one out in this price bracket: 1 TB of disk and 5 TB of monthly transfer for less than the Windows plan. For backup targets, media archives or log retention, that ratio is hard to match, and it is the plan most likely to be worth the abuse-policy homework.

## Who should buy, and who should walk away

Buy SmartHost if you want a cheap KVM box with root, a choice of US city, and a monthly bill small enough that losing one month is not a disaster. Sandboxes, staging environments, small static or WordPress sites, backup nodes and Windows test machines all fit.

Do not buy it if any of these apply:

- You plan to send email, run bulk requests or operate proxies. The suspension stories cluster exactly there.
- You need a funded balance to sit safely. Multiple reviewers say it will not come back.
- You need live chat or phone support. Support here is ticketing, and reviewers describe it as fast when it works and absent when an account is locked.
- You need contractual SLA credits. The 99.99% figure exists, but the remedy path runs through a ticket system you may not be able to reach.
- You want a predictable second-year price. Nothing is published.

## Three things to confirm at checkout

1. The recurring amount, not just the first-term price.
2. Whether the 30-day money-back guarantee applies to your billing cycle, given the terms language about monthly cancellations.
3. Which payment methods the checkout actually offers. The pricing page lists card and PayPal; longer lists circulating in affiliate posts could not be verified.

## Which plan to pick

Running one small site or a test box: the **$3.95 Ryzen NVMe VPS**. Same price as the Block Storage entry plan, newer CPU.

Backups or media storage: the **$6.95 Storage VPS**. 1 TB of disk and 5 TB of transfer is the best value in the lineup.

Windows tooling or a .NET build machine: the **$7.95 Windows VPS**, 20 GB NVMe.

Anything that needs a whole machine, dedicated IPMI access and DDoS protection: start at the **$69.95 Xeon E3** and move up to the $149.95 dual E5 or $239.95 Ryzen 9900X only when you can name the workload that needs 128 GB of RAM.

👉 [Pick a plan and check the current monthly price](https://www.smarthost.net/aff.php?aff=402)
