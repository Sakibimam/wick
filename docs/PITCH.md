# Wick: 3-minute pitch and demo

Problem, then Wick, then the three sponsors in plain words, then the live product. About 430 spoken words, which fits 3:00 at a calm pace. Every demo frame is the live app on Base mainnet.

Read live numbers off the screen; never say a fixed figure. The cost of one AI decision moves with the 0G model and price.

## Script

| Time | On screen | Say |
| --- | --- | --- |
| **0:00 to 0:20** · Problem | Title card, then the X post with the line highlighted (https://x.com/Big14teru/status/2082055357388525631) | "AI agents are starting to trade and run businesses onchain. But every one of them has the same weak spot: a human pays its bills. One builder's trading agent *flatlined for three days in the middle of a league*, because its compute credits ran out. And even when an agent is running, would you trust an AI to set prices with real money?" |
| **0:20 to 0:40** · Wick | Home page hero: "Wick pays for its own brain", the loop drawn around it | "This is Wick, a trading agent that pays for its own brain. Wick runs a small market on Base. Every trade pays it a 0.3% fee, and those fees travel to its own AI account, which pays for its next decision. The AI advises, code sets the price, and the blockchain checks every trade." |
| **0:40 to 1:05** · The three sponsors | Same page; point at each node of the loop as you name it | "Three pieces make that loop work. **0G is the brain.** Every few minutes Wick asks a model on 0G Private Computer how to price, verified in secure hardware and paid from Wick's own 0G balance. **1inch Aqua is the shop.** Wick's money sits in an Aqua strategy, and we wrote a custom SwapVM instruction that checks every trade against the AI's signed price. **Uniswap is the anchor and the reach.** Uniswap's average price keeps every quote honest, and our Uniswap v4 hook lets any Uniswap swap trade with Wick." |
| **1:05 to 1:25** · Demo: the signed price | Home: the latest decision card (bid / ask, expiry countdown, reason, TEE verdict, inferenceId) | "Here's the live price, and it expires in (read the countdown). This is the AI run behind it: the model chose (read) basis points, and here's its reason in plain English. TEE verdict: true. That request's fingerprint is written onchain with the price, so anyone can check which AI call made it." |
| **1:25 to 1:50** · Demo: a real trade | Home: "Trade the signed price", Pay 0.10 USDC, wallet popup, confirm, receipt | "Now I'll trade ten cents from my own wallet. The 1inch router checks the agent's signature, the expiry, and that the price sits close to Uniswap's, and only then fills. That fee has just started its trip to Wick's next thought." |
| **1:50 to 2:05** · Demo: Uniswap v4 | Ledger: the outside fills through hook 0x1A35…2888 | "These fills came from outside wallets through our Uniswap v4 hook: an ordinary Uniswap swap that landed on Wick's AI price." |
| **2:05 to 2:20** · Demo: the guard | Ledger: 0G compute, the list of AI runs with cost; expand one "Refused" row | "Every AI run is listed with its bill. And when the model breaks a rule, like this one leaning the wrong way for its inventory, the guard throws the answer away before it's ever signed. (read) refused, zero bad prices posted." |
| **2:20 to 2:35** · Demo: the money route | Ledger: funding rows, CCIP send, unwrap, deposit; then 0G fuel balance | "And this is the money route: fees convert on Uniswap, Chainlink CCIP carries them to the 0G chain, and they land in the agent's own compute account. Every AI run since has been billed from there." |
| **2:35 to 3:00** · Close | Home: the fuel gauge and budget tier, then the end card | "When money runs low, Wick doesn't crash. It switches to a cheaper model, quotes wider, and finally stops cleanly; with no fresh signature, the pool refuses every trade. It's live on Base mainnet today, and what it needs next is volume. Wick: an AI agent that earns its keep, limits its own risk, and proves every decision onchain." |

End card: `wick.earn-shield-alerts.workers.dev` · `github.com/Sakibimam/wick` · 0G · 1inch · Uniswap.

## Before you record

1. **Top up the agent's Base gas.** The home page reads "Base gas runway 0.73 days" on 2026-11-07. Send about 0.001 ETH on Base to the agent `0xeF2E5ba8becc666b4B7BBfEB8f7d851af40Fd953`; under 0.00003 ETH the tier drops to PAUSED and every swap is refused.
2. **Merge and redeploy** (`cd web && bun run cf:deploy`) so the architecture page and the deck match the repo.
3. **Use a recording wallet** with about 0.20 USDC and a little ETH on Base. The strategy fills at most 0.11 USDC per swap right now, so pay 0.10.
4. **Start the trade with more than 3 minutes on the price countdown,** so the quote can't expire mid-take.
5. **Open these tabs in order:** the X post, home, ledger, Basescan for your own fill.
6. **Capture at 1440 wide, browser zoom 125 to 150%,** and zoom in on the element each line names.
7. **Skip the "next funding run" figure.** While gas is low it shows the gas top-up threshold, not the bridge, and needs explaining.

## Optional beat, if you have 15 seconds spare

Cut the budget and show the chain refusing: set `vars.SPEND_CAP_PER_DAY_WEI` to `"0"` in `web/wrangler.jsonc`, deploy, let the price expire, swap again and show `StaleQuote`. Say: "Cut its AI budget, and no fresh price gets signed. The 1inch router refuses the same swap: no paid thought, no trade." Restore `"1000000000000000000"` and deploy again afterwards. Full steps in [DEMO-SCRIPT.md](DEMO-SCRIPT.md).
