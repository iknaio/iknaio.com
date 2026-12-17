---
title: "Large Graphs, Clear Trails"
date: 2026-12-17
draft: false
description: "Pathfinder can now filter the graph by value, time and asset, focus on the trail of one or two addresses, show an overview map of large graphs, and follow funds through six more bridge protocols."
tags: ["pathfinder", "filters", "bridges", "cross-chain", "product-update"]
image: "images/insights/large-graphs-clear-trails/cover.png"
posttype: "news"
---

<style>
.content figcaption { font-size: .85rem; color: var(--color-dark-soft); margin-top: 8px; text-align: center; }
</style>

A case starts with one address and a few transfers. A week later the graph
holds hundreds of them: small top-ups, spam, activity from months before the
incident, assets that play no part in the question. The trail that matters is
still there, somewhere in the middle.

The 26.12 release of [Pathfinder](https://app.iknaio.com) brings three tools
for large graphs. **Filters** narrow the graph down by value, time and asset.
**Focus** keeps the trail of one or two addresses and greys out the rest. An
**overview map** shows where on the graph the current view sits. Together
with the 26.11 release, Pathfinder also follows funds through **six more
bridge protocols** to the other blockchain.

## Filters

The filter icon in the toolbar opens three filters:

- **Tiny transfers** hides transfers below 10 USD, or 10 in the currency set
  in the dashboard (EUR, for example). The limit can be changed and is
  remembered.
- **Time** keeps any time, one day or a date range. The range can be typed or
  picked on an activity strip that shows the transfers per day: a click on a
  bar picks its day, a drag picks a period, and the start and end of a period
  can be dragged on their own. Quiet stretches are folded, so busy days keep
  their width.
- **Assets** shows one chip per asset on the graph. Both sides of a swap stay
  when either asset is shown.

Filtered transfers disappear together with the addresses that only they
reach. The starting points of a case always stay on the graph. With **Grey
out instead of hiding**, the filtered part stays visible but dimmed.

<figure class="figure-center"><img src="/images/insights/large-graphs-clear-trails/figure-1-filters.png" alt="Pathfinder with the Filters panel open: Hide tiny transfers switched on, 20 transfers under 10.00 USD greyed out, the time strip and the asset section below" loading="lazy"><figcaption>Figure 1: The Filters panel. Transfers under 10 USD are greyed out instead of hidden.</figcaption></figure>

Filters change the view, not the case: nothing is deleted, and filters are not
saved in graph files. A row below the toolbar names every active filter, with
an × to remove each one and a "Clear all" to remove them together.

## Focus

Filters decide what is on the graph. Focus decides which trail on it matters
right now. It starts from the Focus button in the toolbar, from **Focus on
address** in the right-click menu, or with the F key, and depends on what is
selected:

- **One** address or transaction: its sources and destinations stay in full
  colour, the rest is greyed out.
- **Two**: only the paths between them stay.
- **More**: the sources and destinations of any of them.

<figure class="figure-center"><img src="/images/insights/large-graphs-clear-trails/figure-2-focus.png" alt="Focus on one source and one destination with keep time order switched on: two paths stay in full colour, the rest of the graph is greyed out" loading="lazy"><figcaption>Figure 2: Focus on one source and one destination. Only the paths between them stay in full colour.</figcaption></figure>

In transaction view, the focus row has a switch called **keep time order**.
With it, a transfer counts only if it happened after the funds could have
reached its sender. The result shows whether the money could have flowed
along a path in time, not whether it did: amounts are not compared.

## Overview map

When part of a graph is off screen, a small map in the bottom right corner
shows the whole graph with the visible part framed. A click or a drag on the
map moves the view there. The map can be hidden and brought back.

## Bridges

With the 26.11 release, Pathfinder detects bridge transfers through Across,
deBridge, LayerZero (including Stargate and USDT0), Wormhole, Relay and
Circle's CCTP, on top of THORChain and Symbiosis.

- **One bridge, both sides:** between Ethereum and the eight
  [Lite blockchains](/insights/pathfinder-lite/), such as BNB Smart Chain,
  Arbitrum and Base, Pathfinder pairs the departure with its arrival. The
  graph shows one bridge from the sender to the recipient, and the trail
  continues on the other blockchain.
- **Where the funds went:** when a bridge leaves the blockchains Iknaio
  covers, the bridge still names the destination, for example Solana or
  Linea.
- **Protocol and explorer:** the bridge panel names the protocol and links the
  transfer in the protocol's own explorer (Across, Relay, Wormhole and CCTP).
- **Routes to the bridge:** where funds pass through routers between the
  sender and the bridge, Pathfinder draws these transfers from the sender's
  address to the bridge.

<figure class="figure-center"><img src="/images/insights/large-graphs-clear-trails/figure-3-bridge.png" alt="A deBridge transfer in Pathfinder: 299.64k USDC leave an address on BNB Smart Chain and 299.40k USDC arrive at the same address on Ethereum, drawn as one bridge" loading="lazy"><figcaption>Figure 3: A deBridge transfer from BNB Smart Chain to Ethereum, drawn as one bridge.</figcaption></figure>

## More in this release

- **Multi-selection panel:** selecting several addresses or transactions
  shows the value that moved into, out of and within the selection, and the
  totals, balance and active period of the selected addresses.
- **Search highlights the graph:** while typing in the search bar, matching
  addresses and transactions on the graph light up.
- **Actor profiles:** a click on an actor's name opens its profile, with
  websites, jurisdictions and a list of its tagged addresses.
- **More tagged addresses:** 13.2 million in this release and 28.9 million in
  the one before, most of them exchange deposit addresses.
- **More swaps on Ethereum:** PancakeSwap v3, 0x, 1inch limit orders and
  UniswapX are now recognised.
- **Expanding stops at CoinJoins and services:** expanding the graph no longer
  continues through a mixing transaction or an address that pools funds, such
  as an exchange.
- **Light and dark mode:** the dashboard follows the system setting.

## Getting access

Filters, focus and the overview map are in
[Pathfinder](https://app.iknaio.com) now. Bridges between Ethereum and the
Lite blockchains are available to every account with the Lite blockchains
enabled. Questions and feedback are welcome through our
[contact page](/contact/).
