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
| 🛡️ **Agent ID gate** | Wallets without an Agent ID are blocked and counted. No captchas, no KYC forms. |
| 🎫 **Human Pass** | A free, soulbound NFT. One wallet, one pass. |
| 🎯 **Quests & campaigns** | Hold-NFT, hold-token, use-dApp and check-in-streak tasks. Any project can launch its own. |
| 🧮 **HumanScore** | A public 0–100 score on-chain that any contract or app can read. |
| 🌐 **Ecosystem Quest** | Collect badges from other BNB Chain projects, verified fully on-chain. |
| 📤 **Clean exports** | Real-player lists as CSV + Merkle root, ready for a fair airdrop. |

### Repositories

| Repo | What's inside |
|---|---|
| [`zerobots`](https://github.com/zero-bots/zerobots) | Smart contracts, web app, API and indexer |
| [`zero-bots`](https://github.com/zero-bots/zero-bots) | This profile and brand assets |

### For builders

- 📖 Integrate HumanScore in minutes: [Developer guide](https://github.com/zero-bots/zerobots#-for-developers)
- 🔌 REST: `GET https://zerobots.network/api/human/{address}`
- 🐛 Found a bug? [Open an issue](https://github.com/zero-bots/zerobots/issues/new/choose) · 🔐 Security: see our [security policy](https://github.com/zero-bots/zerobots/blob/main/SECURITY.md)

<p align="center">
  <sub>Built on BNB Chain · Points and badges are not tokens and have no cash value.</sub>
</p>
