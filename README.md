<a href="https://zerobots.network"><img src="assets/hero.png" alt="ZeroBots: Zero bots. Real players. The anti-sybil quest layer for BNB Chain." width="100%"></a>

<p align="center">
  <a href="https://zerobots.network"><img alt="Website" src="https://img.shields.io/badge/zerobots.network-C6FF3D?style=for-the-badge&logo=googlechrome&logoColor=0B0E11"></a>
  <a href="https://zerobots.network/app"><img alt="Open the app" src="https://img.shields.io/badge/Open_the_app-12161C?style=for-the-badge&logo=bnbchain&logoColor=C6FF3D"></a>
  <a href="https://x.com/zero_bots"><img alt="X @zero_bots" src="https://img.shields.io/badge/@zero__bots-12161C?style=for-the-badge&logo=x&logoColor=F2F4F7"></a>
  <a href="https://t.me/zerobots_news"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-12161C?style=for-the-badge&logo=telegram&logoColor=C6FF3D"></a>
  <a href="https://discord.gg/PDwxmY8Bh"><img alt="Discord" src="https://img.shields.io/badge/Discord-12161C?style=for-the-badge&logo=discord&logoColor=C6FF3D"></a>
  <a href="https://www.youtube.com/@zero_bots"><img alt="YouTube" src="https://img.shields.io/badge/YouTube-12161C?style=for-the-badge&logo=youtube&logoColor=C6FF3D"></a>
</p>

<p align="center">
  <a href="https://zerobots.network/status"><img alt="Live on-chain count" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fzerobots.network%2Fapi%2Fstatus&query=%24.checks%5B%3F(%40.name%3D%3D'Public%20API%20reads')%5D.detail&label=live%20on%20BNB%20Chain&labelColor=12161C&color=1E2A10&style=flat-square&cacheSeconds=3600"></a>
  <a href="https://zerobots.network/contracts"><img alt="Contracts" src="https://img.shields.io/badge/contracts-verified_on_BscScan-1E2A10?style=flat-square&labelColor=12161C"></a>
  <a href="https://github.com/zero-bots/zerobots/blob/main/LICENSE"><img alt="MIT" src="https://img.shields.io/badge/license-MIT-1E2A10?style=flat-square&labelColor=12161C"></a>
</p>

### Airdrops and quests are farmed by bots. ZeroBots counts only real people.

Only wallets that hold a **Binance Agent ID** can join, so one Agent ID is one player. Wallets without one are blocked and counted. Projects get campaigns that bots can't farm, and every dApp on BNB Chain can ask one on-chain question: *is this wallet a real human?* No captcha, no KYC form.

<table>
  <tr>
    <td width="50%"><a href="https://zerobots.network/app"><img src="assets/card-app.png" alt="ZeroBots quest app"></a></td>
    <td width="50%"><a href="https://zerobots.network/agentic"><img src="assets/card-agentic.png" alt="ZeroBots Agentic"></a></td>
  </tr>
  <tr>
    <td><b>ZeroBots</b> → <a href="https://zerobots.network">zerobots.network</a><br><sub>Free soulbound Human Pass, daily on-chain check-in, quests and badges. Live on BNB Chain mainnet.</sub></td>
    <td><b>ZeroBots Agentic</b> → <a href="https://zerobots.network/agentic">zerobots.network/agentic</a><br><sub>Check any wallet or ask the free AI assistant. Any agent can add ZeroBots with one line in its tools.</sub></td>
  </tr>
  <tr>
    <td><a href="https://fairdrop.zerobots.network"><img src="assets/card-fairdrop.png" alt="Fair Drop"></a></td>
    <td><a href="https://scout.zerobots.network"><img src="assets/card-scout.png" alt="Token Scout"></a></td>
  </tr>
  <tr>
    <td><b>Fair Drop</b> → <a href="https://fairdrop.zerobots.network">fairdrop.zerobots.network</a><br><sub>An airdrop site on another origin whose assistant asks ZeroBots which wallets are human.</sub></td>
    <td><b>Token Scout</b> → <a href="https://scout.zerobots.network">scout.zerobots.network</a><br><sub>Solana token due-diligence agent. Every number in the memo links to its source.</sub></td>
  </tr>
</table>

### ▶ Watch

| Video | Length / language |
|---|---|
| [ZeroBots demo](https://zerobots.network/demo) | 65 s, on the website |
| [ZeroBots on the open agentic web](https://youtu.be/w8AVEyglHnk) | English |
| [Token Scout walkthrough](https://youtu.be/84gb_l0JV_s) | 2:19, English |

### 🧩 For builders

```solidity
interface IHumanScore {
    function isHuman(address user) external view returns (bool);  // Agent ID + Human Pass
    function scoreOf(address user) external view returns (uint8);  // 0–100
}
```

- **REST:** `GET https://zerobots.network/api/human/{address}` · [OpenAPI](https://zerobots.network/openapi.json)
- **Agents:** add `"tools": ["https://zerobots.network/agentic/zerobots"]` · [skill.md](https://zerobots.network/skill.md) · [llms.txt](https://zerobots.network/llms.txt)
- **Guide:** [integrate in minutes](https://github.com/zero-bots/zerobots#-for-developers)

### ⛓ Contracts on BNB Chain mainnet

All verified on BscScan. Live health check: [zerobots.network/status](https://zerobots.network/status).

| Contract | Address |
|---|---|
| HumanScore | [`0x1dAD223E98580A1742020Ae0BAD2F1b310D50D5B`](https://bscscan.com/address/0x1dAD223E98580A1742020Ae0BAD2F1b310D50D5B#code) |
| HumanPass (soulbound) | [`0x2D85b9baCEc167f6799250d5E146070470e8C831`](https://bscscan.com/address/0x2D85b9baCEc167f6799250d5E146070470e8C831#code) |
| CheckIn | [`0xa924da528090167a66aB5d896e867CF1Df940753`](https://bscscan.com/address/0xa924da528090167a66aB5d896e867CF1Df940753#code) |
| QuestRegistry | [`0xf8096aE7AF38a20177552a8cf43661A685C7EAF3`](https://bscscan.com/address/0xf8096aE7AF38a20177552a8cf43661A685C7EAF3#code) |
| Badges | [`0x0d0834a3e58B86f44634fC234bc95f719C6afC7E`](https://bscscan.com/address/0x0d0834a3e58B86f44634fC234bc95f719C6afC7E#code) |
| AgentIdVerifier | [`0xBB11fEe62066A90B33B8FAd547cdF5C547712647`](https://bscscan.com/address/0xBB11fEe62066A90B33B8FAd547cdF5C547712647#code) |

### 📦 Repositories

| Repo | What's inside |
|---|---|
| [`zerobots`](https://github.com/zero-bots/zerobots) | Smart contracts, web app, API, agent network |
| [`fair-drop`](https://github.com/zero-bots/fair-drop) | Fair Drop, the open agentic web demo |
| [`token-scout`](https://github.com/zero-bots/token-scout) | Token Scout, the Solana due-diligence agent |
| [`launch-desk`](https://github.com/zero-bots/launch-desk) | Launch Desk, a Rovo agent for marketing launches (Atlassian Forge) |

### ✉ Contact

📮 [contact@zerobots.network](mailto:contact@zerobots.network) · 🐛 [Report a bug](https://github.com/zero-bots/zerobots/issues/new/choose) · 🔐 [Security policy](https://github.com/zero-bots/zerobots/blob/main/SECURITY.md)

<p align="center"><sub>Built by the ZeroBots developer on BNB Chain · Points and badges are not tokens and have no cash value.</sub></p>
