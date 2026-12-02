<p align="center">
  <img src="https://i.ibb.co/jP98Khyh/Nevera-Printers-Real-Documents-Real-Roleplay.png" alt="Nevera Printers - Real Documents, Real Roleplay" width="100%">
</p>

# nevera_printeri — In-game printers for FiveM

Place real printers in the world, load them with paper and toner, and print business cards, A5 and A4 documents. Since 1.2.0 the printers also issue **official cards**: ID cards, licences, job passes and police badge wallets, bound to the real character, with an in-game studio photo and anti-forgery checks. Built for Hard-RP servers: every action is checked on the server.

**Version 1.2.0** · ESX · QBCore · Qbox (auto-detect) · ox_inventory · ox_target

📖 Docs: https://nevera-hard-rp.com/Nevera-Docs/#/docs/printeri/overview
💬 Support: https://discord.gg/MUw2uR5MZ6
🛒 Tebex: *(link)*

> This repository holds the **public files only**: config, locales, install files, SQL migrations and the changelog.
> The resource itself is sold on Tebex and protected with Cfx.re Asset Escrow.

---

## Features

### Printers
- **Three printer sizes** (small, medium, large), each with its own paper capacity, speed and toner
- **Place anywhere** with a ghost preview: scroll to rotate, ENTER to confirm, ESC / right mouse to cancel. Height arrows on the large printer
- **Access per printer:** public, job only, or locked with a 4-digit code
- **Code lockout:** 3 wrong codes in 5 minutes lock the player out of that printer for 5 minutes. Counted per Rockstar license, so a reconnect does not reset it
- **Paper in packs** of 50 sheets. Pickup returns full packs only
- **Black & white or colour** printing. Colour uses more toner. Toner must match the printer size
- **Formats:** business card, A5, A4. Image by direct link (`i.ibb.co`, `fivemanage.com`)
- **Supply stash** per printer: paper and the matching toner only. Owner and admin only
- **Status and print history** with the character name
- **Nevera Court** A4 court documents open in Court's own viewer

### Official cards (new in 1.2.0)
- **56 card designs in 6 categories:** personal, official, business, insurance, access and job passes. One shared layout, so every field sits in the same place on every card
- **Bound to the real character.** Name, surname, date of birth and citizen ID are read from the recipient. The issuer cannot type an identity
- **Pick the recipient** from a nearby list (nearest preselected) or by server ID within 3 m
- **In-game studio photo.** A one-second studio shot with backdrop, light and camera on the recipient. Stored in the database; the item only holds a reference
- **Accessories for the photo:** glasses, hat, mask, earrings and chain can be `auto` (the citizen accepts, items come off for the shot and go back on), `refuse` or `allow`. Declining means no photo and no charge
- **Photo links are off by default.** Each category can allow a URL photo in the config
- **Who may issue:** the boss of the card's job plus up to 2 employees the boss appoints in game (*Manage issuers* on the printer). Issuers must be on duty
- **First ID card desk:** an NPC at the police station issues the first ID card when no police issuer is on duty. A player who already has a valid ID card is refused
- **Driver licence:** the driving school only marks the exam as passed. The police issue the licence card, and the class comes from the character's metadata
- **Expiry and duplicates:** validity per card (for example ID card 365 days). Expired cards show a red stamp. Prices and validity are set per card in the config
- **Server name** printed on every card, with font, colour and effect from the config
- **Free image card** on the Card menu can be turned off or limited to chosen jobs
- **Currency** symbol and position from the config (default `$`)

### Police badge wallets (new in 1.2.0)
- Leather badge wallet with an ID card on the left and a **metal badge** on the right
- **6 units:** LSPD, BCSO, SAHP, SWAT, Port Police and Traffic Division
- **Normal, Command Staff and Inspector / Detective** wallets (14 in total)
- **39 badges.** The script picks the badge and the wallet from the recipient's **job and grade**. The client can never choose an image
- Rank names in English from the config. Badge number typed by the issuer
- Units without a job on your server stay off until you set the job name in the config

### Anti-forgery
- **Hidden printer trace** in every official document (which printer, who, when)
- **Live hologram and ✓ VERIFIED** on genuine cards
- **PRINT COPY watermark** on free-image business cards, so they cannot pass as official
- **Police check:** officers on duty can check their own card or a nearby player's cards: VALID, EXPIRED, REVOKED, NOT OWNER or NOT IN REGISTRY (forgery). A forgery alerts the admins and shows the printer trace

### Abuse protection
- **Hourly limits** per player, per printer and for cards. Over the limit is refused with no charge
- **In-game admin alerts** with sound when a player hits a limit again and again
- `/printer_abuse`, `/printer_goto`, `/printer_back` for staff
- **Discord webhooks** for cards, prints and alerts. The URLs live in `server.cfg`, never in the config. Sent from a queue (1 per second) so prints never wait on HTTP

### General
- **Admin commands** with a required reason, written to an audit table
- **5 languages:** English, Croatian, German, Spanish, French
- **Performance:** 0.01 ms idle, printers spawn within 50 m and despawn past 60 m

## Requirements

`oxmysql` · `ox_lib` · `ox_inventory` · `ox_target` · ESX, QBCore or Qbox

Optional for the studio photo: `screencapture` or `screenshot-basic`. Without either, the game's built-in headshot is used.

## Install

1. Put `nevera_printeri` in `resources`
2. Paste the items from `install/ox_items.lua` into `ox_inventory/data/items.lua`
3. Copy `install/img/*.png` to `ox_inventory/web/images/`
4. `server.cfg`:

```cfg
ensure oxmysql
ensure ox_lib
ensure ox_inventory
ensure ox_target
ensure screencapture      # optional, for the studio photo
ensure nevera_printeri

add_ace group.admin nevera_printeri.admin allow

# Discord webhooks (optional). Use set, not setr, so clients never see them.
set nevera_printeri_webhook_cards  "https://discord.com/api/webhooks/..."
set nevera_printeri_webhook_prints "https://discord.com/api/webhooks/..."
set nevera_printeri_webhook_alerts "https://discord.com/api/webhooks/..."
```

The SQL runs by itself on start (migrations 001–010). Full guide: [`install/README.md`](install/README.md)

Updating from 1.1.0: replace the resource, keep your `config.lua` and copy only the new blocks into it. Run `refresh` before `restart nevera_printeri`.

## Admin commands

All need `nevera_printeri.admin`.

| Command | What it does |
|---|---|
| `/printer_lock [id] [code] [reason]` | Lock a printer with a code |
| `/printer_unlock [id] [reason]` | Unlock without the code |
| `/printer_job [id] [job] [reason]` | Restrict to one job |
| `/printer_public [id] [reason]` | Make public |
| `/printer_abuse` | List recent abuse alerts |
| `/printer_goto [player id]` | Teleport to a player. Without an id: the player from the last alert |
| `/printer_back` | Return to where you were before `/printer_goto` |
| `/printer_cardpreview [templateId]` | Show a card with sample text to tune positions. Does not print or charge |
| `/printer_studiotest` | Test the studio photo framing on yourself |

## Config highlights (new in 1.2.0)

| Key | What it does |
|---|---|
| `Config.CardTemplates` / `CardTemplateLayout` | Cards, fields, price, validity, issuer job, positions |
| `Config.ServerName` | Server name on every card (text, font, colour, effect) |
| `Config.PhotoStudio` | Studio photo size, camera, light, accessory rules, URL photos per category |
| `Config.FirstIdDesk` | Police station NPC desk for the first ID card |
| `Config.MaxIssuersPerJob` | How many employees a boss may appoint (2) |
| `Config.FreeImage` | Free image card on/off and per job |
| `Config.Verify` | Jobs that may check cards, on duty, distance |
| `Config.Limits` | Prints and cards per hour |
| `Config.AdminAlert` | In-game admin alerts and sound |
| `Config.BadgeWallet` | Police units, ranks, badges and wallets |
| `Config.Currency` | Money symbol and position |
| `Config.Debug.AllowSelfTarget` | Issue a card to yourself. **Test servers only, keep `false` live** |

## What is open in the escrowed resource

**Open:** `config.lua`, `locales/`, `sql/`, `html/`, `install/`, `shared/enums.lua`, `shared/url.lua`
**Encrypted:** `server/`, `client/`, `bridge/`

## Changelog

See [`CHANGELOG.md`](CHANGELOG.md).

---

Made by **Nevera** for Nevera Hard RP.
