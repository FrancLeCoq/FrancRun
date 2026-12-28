# 🐓 FrancRun

> A Telegram Mini App game built on the $FRANC token ecosystem — *Francis Le Coq*

[![Telegram](https://img.shields.io/badge/Play-Telegram-blue?logo=telegram)](https://t.me/FrancisLeCoqBot/FrancRun)
[![Solana](https://img.shields.io/badge/Powered%20by-Solana-purple?logo=solana)](https://solana.com)

---

## 🎮 Play Now

**[▶ Launch FrancRun on Telegram](https://t.me/FrancisLeCoqBot/FrancRun)**

---

## 📖 How to Play

Collect golden eggs and dodge enemies across **11 levels** of increasing difficulty.

| Milestone | Effect |
|---|---|
| 30 eggs | +1 level |
| Level 4 | 🔫 Pistol unlocked |
| Level 7 | 💥 Screen clear + breather |
| Level 11 | 💀 Sudden Death — fight to the end! |

**The sky over Paris changes as you climb:** dawn (levels 1–2) → daylight (3–4) → sunset (5–6) → night (7–8) → storm (9–10) → Paris on fire (11).

**Know your raptors:** 🔴 red ones fly straight, 🟢 green ones hunt you down (your pistol targets them), 🟣 spiked helmets are bigger and tougher, 🔥 flaming ones are the elite.

**Controls:**
- 📱 **Mobile** — Drag to move or use the joystick (toggle bottom-right)
- 🖥️ **Desktop** — Move your mouse

---

## 💎 $FRANC Holder Bonuses

Hold [$FRANC](https://solana.com) in your Solana wallet to unlock exclusive in-game advantages:

| Benefit | Without $FRANC | With $FRANC |
|---|---|---|
| ❤️ Lives | 1 | **10** |
| 🔫 Weapon | Basic | **Triple shot** |

> Connect your wallet via [@FrancisLeCoqBot](https://t.me/FrancisLeCoqBot) or the in-game wallet button.

---

## 🏗️ Tech Stack

| Layer | Technology |
|---|---|
| 🎮 Game | Vanilla HTML5 Canvas + JavaScript |
| 📱 Platform | Telegram Mini App (WebApp API) |
| ☁️ Backend | Supabase Edge Functions (Deno) |
| 🔗 Blockchain | Solana RPC — $FRANC token detection |
| 🤖 Bot | @FrancisLeCoqBot (Telegram Bot API) |
| 🌐 Hosting | GitHub Pages |

---

## 🗂️ Project Structure

```
FrancRun/
├── index.html          # Game (HTML5 Canvas, all-in-one)
├── coq_sprites.webp    # Player sprite used in game: body + separate legs, for the run animation
├── oeuf.webp           # Golden egg used in game
├── coq_pilote.png      # Original player artwork (source of coq_sprites.webp)
├── piece_1f.png        # Original egg artwork (source of oeuf.webp)
├── ancien-jeu/         # The game with its original graphics, kept as is for nostalgia
└── README.md

Wallet/ (separate repo)
└── connect-wallet.html # Universal wallet connection page

Backend (Supabase Edge Functions)
├── bot-handler/        # Telegram webhook — all commands
├── check-franc/        # Verify $FRANC balance
├── link-wallet/        # Link Solana address
└── save-score/         # Leaderboard
```

---

## 🤖 Bot Commands

| Command | Description |
|---|---|
| `/connect` | Link your Solana wallet |
| `/disconnect` | Unlink your wallet |
| `/status` | Check your $FRANC balance |
| `/play` | Launch FrancRun |

---

## 🔐 Wallet Connection

The wallet connection is handled via a dedicated Mini App:

**[t.me/FrancisLeCoqBot/wallet](https://t.me/FrancisLeCoqBot/wallet)**

- Paste your Solana public address
- $FRANC balance is checked in real-time
- One wallet per Telegram account
- Bonuses apply instantly across all games

---

## 🏆 Leaderboard

Top 10 scores are tracked globally via Supabase.  
$FRANC holders are identified with a 💎 badge.

---

## 🌐 Community

| Platform | Link |
|---|---|
| 🤖 Telegram Bot | [@FrancisLeCoqBot](https://t.me/FrancisLeCoqBot) |
| 🐔 The Chicken Coop | [Join the group](https://t.me/+your_invite_link) |
| 🎮 Play FrancRun | [Launch game](https://t.me/FrancisLeCoqBot/FrancRun) |

---

## 📄 License
© 2026 [$FRANC by FRANCIS LE COQ]. Tous droits réservés.

Ce jeu et son code source sont une création originale dans le cadre du projet $FRANC.
Le code est fourni à titre de consultation. Toute reproduction, redistribution,
modification ou réutilisation, totale ou partielle, sans autorisation écrite
préalable de l'auteur est interdite.

$FRANC / Le Coq Francis et leurs visuels sont des marques du projet.


© 2026 [$FRANC by FRANCIS LE COQ]. All rights reserved.

This game and its source code are proprietary works created for the $FRANC project.
The source code is made available for inspection purposes only. No part of this game, its source code, assets, or related materials may be copied, reproduced, distributed, modified, published, or otherwise reused without the prior written consent of the copyright holder.

$FRANC, Francis Le Coq, and all related names, logos, characters, and visual identities are trademarks and intellectual property of the project.
