# LisaHost pricing: how much is a residential-IP VPS per month, is the ¥499/year plan really cheaper, and which tier do you need? (all plans, China latency, refund terms)

LisaHost's cheapest US residential-IP VPS is **¥68 per month**, and the plan most buyers end up on is the **¥499 per year** version of the same 9929 line, which works out to about **¥41.6 a month**. Every plan on the price page ships with instant setup and a **48-hour unconditional refund**, so testing one costs you two days, not a year.

What follows is the full price picture: the seven plans in the US 9929 dual-ISP residential line, the annual specials in other locations, the arithmetic behind the annual discount (and the traffic you give up for it), where the unlimited-traffic tiers are a bad deal, measured latency from mainland China, and the quirks that surprise first-time buyers.

> **Quick pick**
> - **Most people:** Lite at ¥68/month, or the ¥499/year plan if 600GB instead of 1000GB is enough.
> - **Around 2TB of traffic:** Basic at ¥88/month, which also lifts the port to 60Mbps.
> - **Several projects or CPU-heavy work:** Advanced at ¥158/month for 2 cores, 2GB RAM, 4000GB and 80Mbps.
> - **Unlimited traffic:** only if you genuinely push past 1000GB a month. The ¥498 unlimited tier runs at 20Mbps, slower than the ¥68 tier's 50Mbps.
>
> 👉 [Check the current LisaHost plan list, stock and prices](https://lisahost.com/aff.php?aff=17785)

## The US 9929 dual-ISP residential line: all seven plans

This is the product group with the ¥68 entry price: Los Angeles, 9929 premium transit, dual-ISP home-broadband residential IP, KVM virtualisation, one IPv4, Windows installation supported. It is one product group on LisaHost's site, not the company's entire catalogue; other locations and product classes are in the next table.

| Plan | Specs | Price | Billing | Order |
| --- | --- | --- | --- | --- |
| Lite | 1 core / 1GB / 10GB NVMe / 50Mbps / 1000GB | ¥68 | monthly | [Order Lite](https://lisahost.com/aff.php?aff=17785) |
| Basic | 1 core / 1GB / 20GB NVMe / 60Mbps / 2000GB | ¥88 | monthly | [Order Basic](https://lisahost.com/aff.php?aff=17785) |
| Advanced | 2 cores / 2GB / 40GB NVMe / 80Mbps / 4000GB | ¥158 | monthly | [Order Advanced](https://lisahost.com/aff.php?aff=17785) |
| Deluxe | 4 cores / 4GB / 80GB NVMe / 100Mbps / 8000GB | ¥899 | monthly | [Order Deluxe](https://lisahost.com/aff.php?aff=17785) |
| Unlimited Lite | 2 cores / 2GB / 40GB NVMe / **20Mbps** / unmetered | ¥498 | monthly | [Order Unlimited Lite](https://lisahost.com/aff.php?aff=17785) |
| Unlimited Pro | 4 cores / 4GB / 80GB NVMe / 50Mbps / unmetered | ¥1,288 | monthly | [Order Unlimited Pro](https://lisahost.com/aff.php?aff=17785) |
| Annual special | 1 core / 1GB / 10GB NVMe / 50Mbps / **600GB/month** | ¥499 | yearly | [Order the annual plan](https://lisahost.com/aff.php?aff=17785) |

All prices are in Chinese yuan. The vendor advertises this line for TikTok operation, ChatGPT, US streaming catalogues, and Amazon/TEMU/ETSY seller work; that is marketing copy from the product page, not a tested result.

## Annual specials in other locations, from ¥399/year

LisaHost runs a separate "special annual" group where each data centre gets a trimmed yearly plan. Prices below are as displayed on that page. Only the 9929 annual entry publishes a full spec block (1 core, 1GB, 10GB NVMe, 50Mbps, 600GB/month), so open the cart entry and read the spec list for the location you want before paying.

| Annual plan | Location / network | Price per year | Order |
| --- | --- | --- | --- |
| US 4837 dual-ISP residential | Los Angeles, 4837 China-return optimisation | ¥399 | [Order](https://lisahost.com/aff.php?aff=17785) |
| US New York dual-ISP residential | New York | ¥399 | [Order](https://lisahost.com/aff.php?aff=17785) |
| US Chicago dual-ISP residential | Chicago | ¥399 | [Order](https://lisahost.com/aff.php?aff=17785) |
| Singapore native IP | Singapore BGP, not China-optimised | ¥466 | [Order](https://lisahost.com/aff.php?aff=17785) |
| UK dual-ISP residential | UK BGP, not China-optimised | ¥466 | [Order](https://lisahost.com/aff.php?aff=17785) |
| Japan native IP, large bandwidth | Japan, China-optimised | ¥499 | [Order](https://lisahost.com/aff.php?aff=17785) |
| Germany 9929 dual-stack native IP | Frankfurt, 9929 | ¥499 | [Order](https://lisahost.com/aff.php?aff=17785) |
| Hong Kong triple-carrier direct | CMI / CU2 / CN2 | ¥566 | [Order](https://lisahost.com/aff.php?aff=17785) |
| Korea dual-ISP residential | Korea, triple-carrier optimisation | ¥699 | [Order](https://lisahost.com/aff.php?aff=17785) |
| Vietnam dual-ISP residential | Vietnam | ¥699 | [Order](https://lisahost.com/aff.php?aff=17785) |
| Hong Kong iCable dual-ISP residential | Hong Kong local IP | ¥699 | [Order](https://lisahost.com/aff.php?aff=17785) |
| Taiwan native IP | Taiwan BGP, not China-optimised | ¥766 | [Order](https://lisahost.com/aff.php?aff=17785) |
| Hong Kong HGC dual-ISP residential | Hong Kong local IP, triple-carrier optimised | ¥799 | [Order](https://lisahost.com/aff.php?aff=17785) |
| Los Angeles Astound home-broadband VDS | Static residential VDS | ¥899 | [Order](https://lisahost.com/aff.php?aff=17785) |
| Seattle Atlas home-broadband VDS | Static residential VDS | ¥899 | [Order](https://lisahost.com/aff.php?aff=17785) |
| Japan ISP static residential VDS | Static residential VDS | ¥899 | [Order](https://lisahost.com/aff.php?aff=17785) |
| Japan IIJ dual-ISP native residential VDS | Static residential VDS | ¥999 | [Order](https://lisahost.com/aff.php?aff=17785) |
| Germany dual-ISP residential VDS | Static residential VDS | ¥1,099 | [Order](https://lisahost.com/aff.php?aff=17785) |
| North Carolina Spectrum home-broadband VDS | Static residential VDS | ¥1,099 | [Order](https://lisahost.com/aff.php?aff=17785) |

## Monthly versus annual: what the ¥499 actually saves, and what it costs you

Twelve months of Lite at ¥68 is **¥816**. The annual special is **¥499**, so you save **¥317**, or roughly **39%**, and your effective monthly rate drops to ¥41.6. That matches the vendor's own "only ¥41 a month" line, and the arithmetic is the vendor's own price list, nothing fancy.

The catch is traffic. Monthly Lite gives you **1000GB**; the annual plan gives you **600GB per month**. You are buying 40% less monthly transfer in exchange for a 39% lower price. If your workload is a handful of accounts and browser sessions, 600GB is far more than you will touch. If you are proxying downloads or running scrapers, the annual plan will hit its cap and the saving evaporates the moment you need to add a second box.

Only the Lite tier has a published annual price. Basic at ¥88, Advanced at ¥158, Deluxe at ¥899 and both unlimited tiers are listed monthly only, which would annualise to ¥1,056, ¥1,896, ¥10,788, ¥5,976 and ¥15,456 respectively if you renewed month to month for a year. No annual discount is published for those, so don't assume one exists at checkout.

👉 [Take the ¥499/year 9929 plan and read its traffic terms](https://lisahost.com/aff.php?aff=17785)

## The unlimited-traffic tiers cost seven times more and give you less bandwidth

This is the part of the price list that trips people up. "Unlimited Lite" is **¥498 per month** with a **20Mbps** port. The plain Lite plan is **¥68 per month** with a **50Mbps** port. You pay 7.3 times as much and get 2.5 times less bandwidth. "Unlimited Pro" fixes the port speed to 50Mbps and adds 4 cores, 4GB RAM and 80GB of disk, but it costs **¥1,288 per month**.

The maths only works one way. A 20Mbps port running flat out moves about 6.5TB in a month, but at that speed you would struggle to move 1000GB comfortably; the real question is whether your monthly transfer genuinely exceeds 1000GB. Below that line, unlimited plans are strictly worse than Lite on both price and speed. Above it, and if the job tolerates 20Mbps, the ¥498 tier starts to make sense as a flat-cost box that cannot generate overage bills.

If what you actually want is CPU and memory rather than unmetered transfer, Advanced at ¥158 gives you 2 cores, 2GB, 4000GB and 80Mbps for a third of the Unlimited Lite price.

## Where the network is fast, and where it falls apart

Independent probes measured these IPs from mainland China on 26 November 2026, averaged across up to 12 probes per carrier, with an evening-peak re-test at 21:00. Treat the numbers as a directional signal, not a guarantee: the probes sit mostly in data centres, and routing changes.

| Plan / location | Telecom | Unicom | Mobile |
| --- | --- | --- | --- |
| Hong Kong triple-carrier direct | 29 ms | 34 ms | 122 ms |
| Taiwan native IP | 82 ms | 238 ms | 76 ms |
| US CERA CN2 GIA / LA CN2 GIA | 165 ms | 166 ms | 180 ms |
| 9929 premium annual (non-native IP) | 174 ms | 170 ms | 186 ms |
| 4837 dual-ISP residential annual | 173 ms | 175 ms | 202 ms (246 / 259 / 282 at peak) |
| Singapore native IP annual | 64 ms | 73 ms | 80 ms, **64% packet loss** |
| Japan native IP annual | 96 ms | 55 ms | 88 ms, **89% loss on Telecom at peak, no reply on Unicom/Mobile** |
| Germany Frankfurt 9929 | 178 ms | 148 ms | 241 ms |
| Korea dual-ISP residential | 396 ms | 371 ms, 33% loss | 184 ms |

Three things worth pulling out of that table. Hong Kong is the only location that looks like a low-latency China box, and even there Mobile sits at 122ms. The US 9929 line holds steady around 170–186ms and actually improves slightly at peak, while the cheaper 4837 residential line degrades to 246–282ms in the evening. Singapore and Japan look excellent on paper and then lose 64% and 89% of packets respectively, which makes them unusable for interactive work regardless of the ping figure.

One labelling caveat: CN2 GIA and CMIN2 tags generally describe the **return** path. A traceroute you run from your own connection shows the outbound path, which may be a different route entirely, so don't judge a plan by outbound hops alone.

## Before you order: four things that cost people money

**Some IP ranges do not answer ping.** LisaHost states this on the product page: at the IP provider's request, part of the range has ICMP blocked. A dead ping is not a dead server. Test on TCP 80/443 before opening a ticket.

**The refund window is 48 hours and it is unconditional.** That is the vendor's stated policy on every plan in this line, and a third-party tracker also records one free IP change. Two days is enough to check latency from your own connection, confirm the IP geolocates where you expect, and test whatever service you bought it for, so do that first rather than on day five.

**Stock comes and goes.** A third-party tracker that follows 12 LisaHost plans lists four of them out of stock; it does not say which. If a cart entry refuses to load or shows sold out, that is stock, not a broken link.

**Reputation, honestly.** Community discussion generally credits the residential IP quality, which is the reason to buy here. The recurring complaints are that the pricing sits high against ordinary VPS, that some servers' network is mediocre, and that a few buyers have reported refund disputes. Weigh that against the 48-hour window: pay monthly or annually with the expectation of testing inside two days, not of a long-term relationship.

On the company itself: the lisahost.com domain was registered in January 2020, and the contact address on the site is in Tai Po, New Territories, Hong Kong. Some third-party articles say the business started in 2017 doing CDN and domain work; that claim could not be verified, so treat 2020 as the date you can actually check.

## Which one to buy

The decision rule is short.

- **You want one cheap US residential IP for account work, streaming or light browsing:** the ¥499/year annual 9929 plan, provided 600GB a month covers you. It is the lowest effective monthly price in the line at about ¥41.6.
- **You will move between 1TB and 2TB, or want a 60Mbps port:** Basic at ¥88/month. The extra 1000GB and 10Mbps cost ¥20 a month more than Lite, which is the best value upgrade on the page.
- **You run several environments, need Windows and real CPU headroom:** Advanced at ¥158/month. 2 cores, 2GB and 4000GB covers most multi-account setups.
- **Your monthly transfer really does pass 1000GB:** Unlimited Lite at ¥498, accepting 20Mbps. If it doesn't pass 1000GB, this plan is worse than Lite on every axis.
- **You need low latency to China rather than a US IP:** the Hong Kong annual at ¥566 is the only plan in the list with sub-35ms Telecom and Unicom readings, with the Mobile caveat above.

Two checks before you pay: confirm the IP range you receive is not in a ping-blocked segment (test on TCP, not ICMP), and confirm the plan is in stock at the moment you order rather than days later. Everything else, including the 48-hour refund, is on the cart page.

👉 [Compare LisaHost's current plans and order the tier you picked](https://lisahost.com/aff.php?aff=17785)
