<p align="center">
  <a href="https://zerobots.network">
    <img src="assets/banner.png" alt="ZeroBots — Zero bots. Real players." width="100%">
  </a>
</p>

<p align="center">
  <a href="https://zerobots.network"><img alt="Website" src="https://img.shields.io/badge/zerobots.network-C6FF3D?style=for-the-badge&logo=googlechrome&logoColor=0B0D10"></a>
  <a href="https://x.com/zero_bots"><img alt="X" src="https://img.shields.io/badge/@zero__bots-12161C?style=for-the-badge&logo=x&logoColor=F2F4F7"></a>
  <a href="https://t.me/zerobots_news"><img alt="Telegram channel" src="https://img.shields.io/badge/Channel-12161C?style=for-the-badge&logo=telegram&logoColor=C6FF3D"></a>
  <a href="https://t.me/zerobots_chat"><img alt="Telegram group" src="https://img.shields.io/badge/Community-12161C?style=for-the-badge&logo=telegram&logoColor=C6FF3D"></a>
</p>

## Zero bots. Real players.

**ZeroBots is the anti-sybil quest layer for BNB Chain.** Only wallets holding a **Binance Agent ID** count — one Agent ID, one player. Projects get campaigns that bots can't farm, and every dApp on BNB Chain can ask one question on-chain:

```solidity
bool real = IHumanScore(ZEROBOTS).isHuman(user);   // Agent ID + Human Pass
uint8 score = IHumanScore(ZEROBOTS).scoreOf(user); // 0–100
```

### What we build

| | |
|---|---|
| 🛡️&nbsp;**[Agent&nbsp;ID&nbsp;Gate](https://zerobots.network/app)** | Wallets without an Agent ID are blocked and counted. No captchas, no KYC forms. |
| 🎫&nbsp;**[Human&nbsp;Pass](https://zerobots.network/app#pass)** | A free, soulbound NFT. One wallet, one pass. |
| 🎯&nbsp;**[Quests&nbsp;&&nbsp;Campaigns](https://zerobots.network/app#quests)** | Hold-NFT, hold-token, use-dApp and check-in-streak tasks. Any project can launch its own campaign in minutes. |
| 🧮&nbsp;**[HumanScore](https://zerobots.network/openapi.json)** | A public 0–100 score on-chain that any contract or app can read. |
| 🌐&nbsp;**[Ecosystem&nbsp;Quest](https://zerobots.network/app#explorer)** | Collect badges from other BNB Chain projects, verified fully on-chain. |
| 📤&nbsp;**[Clean&nbsp;Exports](https://zerobots.network/create)** | Real-player lists as CSV + Merkle root, ready for a fair airdrop. |

### Live products

| Product | What it does | Link |
|---|---|---|
| 🚀&nbsp;**[ZeroBots&nbsp;App](https://zerobots.network/app)** | Human Pass, daily on-chain check-in, quests and badges. Live on BNB Chain mainnet. | [zerobots.network/app](https://zerobots.network/app) |
| 🤖&nbsp;**[ZeroBots&nbsp;Agentic](https://zerobots.network/agentic)** | Check whether any wallet is a real person, or ask the free AI assistant. Agents add ZeroBots with one line in their tools. | [zerobots.network/agentic](https://zerobots.network/agentic) |
| 🪂&nbsp;**[Fair&nbsp;Drop](https://fairdrop.zerobots.network)** | Demo airdrop site whose assistant asks ZeroBots which wallets are human. | [fairdrop.zerobots.network](https://fairdrop.zerobots.network) |
| 🔎&nbsp;**[Token&nbsp;Scout](https://scout.zerobots.network)** | Solana token due-diligence agent. Every number in the memo links to its source. | [scout.zerobots.network](https://scout.zerobots.network) |
| 🧾&nbsp;**[Swap&nbsp;Receipt](https://receipt.zerobots.network)** | What your Solana swaps really cost: price vs market, fees, Jito tips and sandwich checks, with sources. | [receipt.zerobots.network](https://receipt.zerobots.network) |
| 🤝&nbsp;**[Vouchbook](https://vouchbook.zerobots.network)** | A human web of trust on Gno.land: bots are cheap, humans who vouch for each other are not. | [vouchbook.zerobots.network](https://vouchbook.zerobots.network) |
| 🎬&nbsp;**[Demo&nbsp;Video](https://zerobots.network/demo)** | ZeroBots in 65 seconds. | [Watch](https://zerobots.network/demo) · [YouTube](https://www.youtube.com/@zero_bots) |

### Contracts on BNB Chain mainnet

All verified on BscScan · live health check: [zerobots.network/status](https://zerobots.network/status)

| Contract | Role | Address |
|---|---|---|
| HumanScore | Answers isHuman(user) and scoreOf(user) for any dApp on BNB Chain | [`0x1dAD223E98580A1742020Ae0BAD2F1b310D50D5B`](https://bscscan.com/address/0x1dAD223E98580A1742020Ae0BAD2F1b310D50D5B#code) |
| HumanPass | Free soulbound pass, one per Binance Agent ID, never transferable | [`0x2D85b9baCEc167f6799250d5E146070470e8C831`](https://bscscan.com/address/0x2D85b9baCEc167f6799250d5E146070470e8C831#code) |
| CheckIn | Daily on-chain check-in; streaks feed the HumanScore | [`0xa924da528090167a66aB5d896e867CF1Df940753`](https://bscscan.com/address/0xa924da528090167a66aB5d896e867CF1Df940753#code) |
| QuestRegistry | Campaigns, tasks and points that any project can create | [`0xf8096aE7AF38a20177552a8cf43661A685C7EAF3`](https://bscscan.com/address/0xf8096aE7AF38a20177552a8cf43661A685C7EAF3#code) |
| Badges | Badges earned by finishing quests and campaigns | [`0x0d0834a3e58B86f44634fC234bc95f719C6afC7E`](https://bscscan.com/address/0x0d0834a3e58B86f44634fC234bc95f719C6afC7E#code) |
| AgentIdVerifier | Checks Binance Agent ID ownership on-chain (read only) | [`0xBB11fEe62066A90B33B8FAd547cdF5C547712647`](https://bscscan.com/address/0xBB11fEe62066A90B33B8FAd547cdF5C547712647#code) |

### Repositories

| Repo | What's inside | Live |
|---|---|---|
| [<code>zerobots</code>](https://github.com/zero-bots/zerobots) | Smart contracts (Solidity), Next.js web app, public REST API, indexer and agent network | [zerobots.network](https://zerobots.network) |
| [<code>fair&#8209;drop</code>](https://github.com/zero-bots/fair-drop) | Fair Drop, an open agentic web demo that asks ZeroBots who is human | [fairdrop.zerobots.network](https://fairdrop.zerobots.network) |
| [<code>token&#8209;scout</code>](https://github.com/zero-bots/token-scout) | Token Scout, a Solana token due-diligence agent with sourced numbers | [scout.zerobots.network](https://scout.zerobots.network) |
| [<code>swap&#8209;receipt</code>](https://github.com/zero-bots/swap-receipt) | Swap Receipt, the real cost of Solana swaps with CoinGecko data | [receipt.zerobots.network](https://receipt.zerobots.network) |
| [<code>vouchbook</code>](https://github.com/zero-bots/vouchbook) | Vouchbook, a human web of trust realm on Gno.land | [vouchbook.zerobots.network](https://vouchbook.zerobots.network) |
| [<code>launch&#8209;desk</code>](https://github.com/zero-bots/launch-desk) | Launch Desk, a Rovo agent that turns a brief into a Jira launch plan | Atlassian Forge app |
| [<code>zero&#8209;bots</code>](https://github.com/zero-bots/zero-bots) | This profile page and the ZeroBots brand assets | [github.com/zero-bots](https://github.com/zero-bots) |

### Links

| | | |
|---|---|---|
| 🌐&nbsp;**Website** | [zerobots.network](https://zerobots.network) · [App](https://zerobots.network/app) · [Real Humans](https://zerobots.network/humans) · [Create a Campaign](https://zerobots.network/create) · [For Judges](https://zerobots.network/judges) | [Status](https://zerobots.network/status) · [Contracts](https://zerobots.network/contracts) · [Demo Video](https://zerobots.network/demo) |
| 💬&nbsp;**Community** | [X @zero_bots](https://x.com/zero_bots) · [Telegram Channel](https://t.me/zerobots_news) · [Telegram Group](https://t.me/zerobots_chat) | [Discord](https://discord.gg/PDwxmY8Bh) · [YouTube](https://www.youtube.com/@zero_bots) · [Email](mailto:contact@zerobots.network) |
| 🛠️&nbsp;**Developers** | [Developer Guide](https://github.com/zero-bots/zerobots#-for-developers) · [OpenAPI](https://zerobots.network/openapi.json) · [skill.md](https://zerobots.network/skill.md) | [llms.txt](https://zerobots.network/llms.txt) · [Agent Network](https://zerobots.network/agentic) · [REST API](https://zerobots.network/api/human/0x7C31435E13391D793452a5F2ddeaFCf01aE885b6) |
| ✉️&nbsp;**Contact** | [contact@zerobots.network](mailto:contact@zerobots.network) · [Open an Issue](https://github.com/zero-bots/zerobots/issues/new/choose) | [Security Policy](https://github.com/zero-bots/zerobots/blob/main/SECURITY.md) |

<p align="center">
  <sub>Built on BNB Chain by the ZeroBots developer · Points and badges are not tokens and have no cash value.</sub>
</p>
