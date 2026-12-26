# Editorial notes

How the list is written and maintained, so later edits keep the same rules.

## Who reads it

A trader looking for a terminal for a given market and style, and a developer who builds a terminal and wants to see what exists and what to build on.

## Meanings considered for the intro

1. One place for trading terminals across crypto exchanges, DEXs, stocks, futures and the Moscow Exchange. **Chosen.**
2. Entries are grouped by how people trade: manual order flow, automation, code, on-chain. **Chosen, carried by the contents list.**
3. The list is current: links checked, dead products removed, renamed ones updated. **Chosen, as the second line.**
4. It also covers the parts to build your own terminal. **Chosen, as the end of the tagline.**
5. Number of entries. Dropped: it changes with every edit and tells the reader nothing about fit.
6. Free versus paid. Dropped: prices change and the contributing rules keep prices out.

## Tagline variants

1. A curated list of trading terminals, order-flow tools and trading automation platforms.
2. Trading terminals for crypto, stocks, futures and DEXs, grouped by how you trade.
3. Curated trading terminals and the tools around them: order flow, bots, algo platforms, market data and open-source building blocks.
4. Every serious trading terminal in one list, from DOM scalpers to on-chain memecoin desks.
5. Find the right trading terminal: scalping, order flow, bots, on-chain and multi-asset platforms.
6. A curated, link-checked list of trading terminals and the tools traders use with them.
7. Trading terminals, sorted by job: manual execution, order flow, automation and research.
8. Where to trade from: a curated list of terminals for crypto, stocks, futures and DEXs.
9. Trading terminals and order-flow tools, plus the APIs and libraries to build your own.
10. Curated trading terminals, from free crypto scalpers to institutional desks, plus the open-source parts to build one.
11. A curated list of trading terminals for crypto, stocks and futures, with the bots, data sources and open-source building blocks around them. **Winner.**

Why 11 won: it follows the awesome-list form ("A curated list of ..."), names the markets a reader filters by, and says the list also covers what surrounds a terminal (bots, data, building blocks), which explains the later sections. Variant 4 claims "every serious" terminal, which no list can promise. Variant 6 puts freshness in the tagline, where it reads as filler; it moved to its own line with a date. Variants 2, 5 and 7 repeat what the contents list already shows.

## Sections

Sections follow what the reader wants to do, not the vendor type: open-source first (readers who want to self-host or contribute), then crypto, order flow, on-chain, multi-asset and Moscow Exchange terminals, then automation and code, then data and parts. Within a section the most relevant entries come first.

## Review log

### 2026-12-21

Rewrote the list in English, added descriptions and sections, checked every link.

Removed:

- Cryptowatch: shut down, the domain redirects to Kraken.
- Finandy: operations permanently discontinued.
- TabTrader: website and apps offline since August 2026.
- Tuned: site returns errors; the product was sold to SageMaster in 2023.
- Octopus Trade: domain no longer resolves.
- Trade Radar: site unreachable, and no current information about the product.
- Mizar: no current product information found; only the token remains listed.
- Cindicator: an asset-management analytics service, not a trading terminal.
- Trading Strategy: now a DeFi vault analytics site, no longer a trading framework.
- "metatrader" and "tinkoff/alor api" in the data section: replaced by the MetaTrader 5 entry and the ALOR OpenAPI link.

Renamed: 3Commas to QuantPilot, Tiger.Trade to Tiger.com, Polygon.io to Massive, Tinkoff to T-Bank, Padre to Terminal, OctoBot moved to octobot.cloud, CScalp links its English site.

Added: Profitmaker, CCXT Terminal and other current terminals, order-flow tools, on-chain terminals, data sources and building blocks.

### 2026-12-27

- Removed BullX: trading was disabled in June 2026, and the listed address was not the official domain.
- 3Commas is listed again next to QuantPilot: its site is live and no longer redirects, so it was not a rename.
- Added Awesome Trading Bots and Awesome Copy Trading to the related lists.
- Added from proposals: HyperPodium, Sidechair Pine Editor, Equibles, AI K-Stock Data, Moon Catcher Wire and Nyria.
- HyperPodium: the entry says that single trades are copied after a confirmation, because its site calls automatic copying a private pilot.
- Left out LASIIMOV: its terms say that orders are not sent to an exchange, that the service is the counterparty and that it holds the deposits, and they name no company.
- Left out the exchange latency page of NoctHost: it is reference data, not a terminal or a connection. The open data is listed in Awesome Trading Bots.
