# 🖨️ Nevera Printers — v1.2.0

> **Real printers. Real documents. Real roleplay.**
> Place printers in the world, load paper and toner, print business cards, A5/A4 documents — and now **55 official ID cards, licenses, badges and job passes** with the player's photo, a unique serial number and an expiry date.

**ESX · QBCore · Qbox** — auto-detected · **0.01 ms** resmon · **5 languages**

---

## ⭐ Why Nevera Printers?

| | |
|---|---|
| 🪪 **55 ready-made cards** | ID card, driver license, police badge, press card, insurance, 15 job access passes and many more |
| 👔 **Job access passes** | LSPD, BCSO, SWAT, Traffic Police, Maritime Police, EMS, Court, Taxi, Mechanic… — link each pass to **any job** on your server |
| 🏷️ **Your server name on every card** | Empty name box on every card. Set your name once in `config.lua` |
| 🎨 **Choose the look of your server name** | Colour, font, size, bold, uppercase, glow / outline |
| 📸 **Player photo on the card** | Real in-game headshot, not a link |
| 🔢 **Unique serial number** | Every card gets a serial (e.g. `NR000123`) stored in the database |
| ⏳ **Expiry dates** | ID card 365 days, weapon license 180 days, job cards no expiry. All set in config |
| 🛡️ **Hard-RP security** | Server decides everything, nothing can be faked from the client |
| 🔓 **Open config** | Prices, cards, jobs, positions, languages and images are all editable |

---

## 🪪 Card system (NEW in 1.2.0)

### 55 cards included — 420×236 PNG, English, no server branding

| Category | Cards | Count |
|---|---|---|
| 👤 **Personal** | ID card, identification card, driver license, vehicle registration, weapon license, weapons carry license, pilot, fishing, hunting, taxi, cannabis grow, cannabis use | **12** |
| 🏛️ **Official** | Police badge, EMS accreditation, judge, lawyer, prosecutor, supreme court, court access pass, president, press, bodyguard, VIP, donator, certificate | **13** |
| 💼 **Business** | Business permit, craft permit, business card, printer card, blank card | **5** |
| 🚗 **Insurance & vehicle** | Car insurance, car registration, health insurance, home insurance | **4** |
| 🔐 **Access** | Police access pass, hospital access pass, prison access pass, security pass level 1–3 | **6** |
| 👔 **Job access passes** | LSPD, BCSO, SWAT, Traffic Police, Judicial Police, Maritime Police, EMS, Court, Vehicle Inspection, Real Estate, Taxi, Mechanic, Driving Teacher, Vanilla Unicorn, Vineyard | **15** |
| | **Total** | **55** |

✅ Add your own cards: drop a PNG into `html/img/cards/`, add one line to `config.lua`. Cards without an image are hidden automatically.

### 👔 Job passes — works with YOUR jobs
Every card has an `issuerJob` in `config.lua`. Put the job name from your framework and that job's boss can issue it. Don't have a "SWAT" or "Maritime Police" job? Point the pass to any job you have:

```lua
access_maritime_police = { category = 'job', issuerJob = 'maritime', price = 0 },  -- your job name
access_swat            = { category = 'job', issuerJob = 'swat',     price = 0 },
```

### 🏷️ Your server name — your style
Every card has an **empty server-name box** in the top-left corner. No foreign logo, no "RP" prefix — **just your server name**, written by the script on every card.

```lua
Config.ServerName = {
    text      = 'MY SERVER',   -- your server name
    color     = '#FFFFFF',     -- any colour (hex)
    font      = 'Montserrat',  -- font
    size      = 0.045,         -- size (relative to card)
    bold      = true,
    uppercase = true,
    effect    = 'glow',        -- 'none' | 'shadow' | 'outline' | 'glow'
    effectColor = '#FF8C00',
}
```
Override per card if you want a different colour on a dark or light card.

### 🧾 What is printed on the card
- **Photo** — the player's in-game headshot
- **Fields** — name, surname and the card's own fields (category, rank, badge no., VIN, policy no., …)
- **Issued / Valid until** — filled automatically
- **Serial number** — unique, in the database
- **Server name** — from config

### 👮 Who can issue which card
- **Job boss** issues the cards of his job (police → badges & licenses, DOJ → court passes, EMS → accreditations…)
- **Boss can appoint 2 employees** as issuers, tied to Rockstar license + character
- Players **only see the categories they are allowed to issue**
- Every issued card is written to the **document register** with the issuer's name

### 🔁 Lost card? Duplicate desk
- Re-issue **one or all documents** at the duplicate desk
- The **old serial is invalidated** automatically
- Price per duplicate in config (default €150)

### 📸 Photo booth
- Self-service, pay (default €20), get your photo taken
- Photo valid **30 days** — needed for new documents

---

## 🖨️ Printers

- **3 sizes** — small (50 sheets), medium (200), large (500), each with its own speed and toner
- **Ghost-preview placement** — scroll to rotate, ENTER to confirm, ESC to cancel, height on the large printer
- **Access per printer** — 🌐 public · 💼 job only · 🔒 4-digit code
- **Status & print history** with the character name
- **Black & white or colour** — colour uses more toner
- **Business card, A5, A4** with an image (`i.ibb.co`, `fivemanage.com`)
- **Paper packs** of 50 sheets, **supply cabinet** per printer (owner & admin)
- **Nevera Court** A4 documents open in Court's own viewer

---

## 🛡️ Security (Hard-RP)

- 🔐 **Server-authoritative** — the client only asks, the server decides
- 🚫 **Lock code never leaves the server**
- ⛔ **Code lockout** — 3 wrong codes in 5 min → locked 5 min per Rockstar license (reconnect does not reset it)
- 📏 **Distance check** on every action
- 🔂 **One action at a time** per printer — no double prints, no duplicated items
- 💰 **Payment with automatic refund** if anything fails
- ✍️ **Field whitelist** — only letters, numbers and safe characters on cards
- 🔗 **Image links filtered** — no HTML, no scripts, direct images only
- 🧾 **Audit log** — every card issue and every admin command is logged with a reason

---

## 🔓 What is open / 🔒 what is protected

| 🔓 Open — edit freely | 🔒 Protected (Cfx.re Asset Escrow) |
|---|---|
| `config.lua` — prices, cards, jobs, validity, server name | `server/` |
| `locales/` — EN · HR · DE · ES · FR | `client/` |
| `html/` — NUI, card images, CSS | `bridge/` |
| `sql/` — migrations | |
| `install/` — items, images, guide | |
| `shared/enums.lua`, `shared/url.lua` | |

---

## ⚡ Performance
- **0.01 ms** idle and next to a printer
- Printers spawn within 50 m, despawn past 60 m
- Card images are local — no external hosting needed

## 🔌 Compatibility
| | |
|---|---|
| Framework | ESX · QBCore · Qbox (auto-detect) |
| Inventory | ox_inventory |
| Target | ox_target |
| Database | oxmysql (SQL runs automatically) |
| Optional | Nevera Court / Nevera Court Lite |

## 🛠️ Install in 3 steps
1. Put `nevera_printeri` in `resources` and `ensure` it after oxmysql, ox_lib, ox_inventory, ox_target
2. Paste items from `install/ox_items.lua` and copy images to `ox_inventory/web/images/`
3. Set `Config.ServerName` and start the server — SQL runs by itself

## 📚 Docs & Support
- 📖 Docs: https://nevera-hard-rp.com/Nevera-Docs/#/docs/printeri/overview
- 🛠️ GitHub (public files): https://github.com/Nevera-Hard-Rp/nevera_printeri
- 💬 Discord: https://discord.gg/MUw2uR5MZ6

**Made by FeniX**
