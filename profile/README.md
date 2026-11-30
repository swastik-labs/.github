<div align="center">

# 🖥️ Swastik Labs

**My home server lab: self-hosted bots, services, and experiments.**

Everything here runs on an old laptop at home and deploys itself from GitHub.

![Hardware](https://img.shields.io/badge/server-Lenovo%20i3%2011th%20gen-orange?style=flat&logo=lenovo&logoColor=white)
![OS](https://img.shields.io/badge/OS-Ubuntu-E95420?style=flat&logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/runs%20on-Docker-2496ED?style=flat&logo=docker&logoColor=white)
![CI](https://img.shields.io/badge/CI-self--hosted%20runner-2ea44f?style=flat&logo=githubactions&logoColor=white)

</div>

---

## 🤖 What's Running

> Deploy badges update every 30 minutes from each repo's latest deploy on `main`.

### 🌐 Web apps

| Project | What it does | Stack | Status |
| --- | --- | --- | --- |
| 🎒 **Bunkers** | Attendance calculator: how many classes you can skip and still stay above your target | Vite · JS · Docker | ![deploy](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fswastik-labs%2F.github%2Fmain%2Fbadges%2Fbunkers.json&cacheSeconds=1800) |
| 💊 **Medical Tracker** | Phone-friendly tracker for medication doses and test results | FastAPI · SQLite | ![deploy](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fswastik-labs%2F.github%2Fmain%2Fbadges%2Fmedical-tracker.json&cacheSeconds=1800) |

### 🤖 Bots

| Project | What it does | Stack | Status |
| --- | --- | --- | --- |
| 🛡️ **DefenderBot** | Discord community bot: moderation, automod, XP levels, tickets, giveaways | discord.py · Supabase | ![deploy](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fswastik-labs%2F.github%2Fmain%2Fbadges%2Fpvt-discordbot.json&cacheSeconds=1800) |
| ⛏️ **Minecraft Bot** | Discord bot for the Minecraft server | Python · Docker | ![deploy](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fswastik-labs%2F.github%2Fmain%2Fbadges%2Fpvt-minecraft-bot.json&cacheSeconds=1800) |

### 🛠️ Infrastructure

| Project | What it does | Stack | Status |
| --- | --- | --- | --- |
| 📊 **Homelab Dashboard** | "Is everything OK?" dashboard with incidents and private phone alerts | Python · Docker | ![deploy](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fswastik-labs%2F.github%2Fmain%2Fbadges%2Fhomelab-main.json&cacheSeconds=1800) |
| 🎮 **MC Panel** | Self-hosted, Aternos-style Minecraft server manager | FastAPI · Docker SDK · Alpine.js | ![deploy](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fswastik-labs%2F.github%2Fmain%2Fbadges%2Fmcpannel.json&cacheSeconds=1800) |

## 🏗️ Architecture

```mermaid
flowchart LR
    push["💻 git push"] --> actions["GitHub Actions"]

    subgraph laptop["🖥️ Old laptop · Ubuntu · Docker"]
        runner["Self-hosted runner"]
        caddy["Caddy<br/>(.home names)"]
        bunkers["🎒 Bunkers"]
        medical["💊 Medical Tracker"]
        dash["📊 Dashboard<br/>+ incidents"]
        mcpanel["🎮 MC Panel"]
        worlds[("⛏️ Minecraft worlds")]
        immich["📸 Immich photos"]
        bots["🤖 Discord bots"]
        energy["⚡ Energy tracker"]
        ntfy["🔔 ntfy (private)"]
    end

    actions --> runner
    runner -->|"build · deploy · health check · auto-rollback"| bots
    runner --> dash
    caddy --> bunkers & medical & dash & mcpanel & immich
    mcpanel --> worlds
    energy --> dash
    dash -->|"crash or overheat"| ntfy

    me["📱 Me (phone / PC)"] -->|"Tailscale VPN"| caddy
    ntfy -->|"push alert"| me
    friends["🎮 Friends"] -->|"playit.gg tunnel"| worlds
    bots <--> discord["Discord"]
    bots --> supabase[("Supabase")]
```

- **Deploys:** push to `main` → GitHub Actions → the runner on the laptop builds, starts and health-checks the app, and **rolls back automatically** if it fails
- **Access:** nothing is exposed to the internet except the Minecraft tunnel. Everything else is reachable only at home or over **Tailscale**
- **Monitoring:** a custom dashboard records incidents with logs and sends **private phone alerts** through self-hosted ntfy

## ⚙️ The Server

- 💻 **Hardware:** Lenovo laptop, Intel Core i3-1115G4 (11th gen), 8 GB RAM, 512 GB NVMe
- 🐧 **OS:** Ubuntu Server
- 🐳 **Stack:** every service runs in its own Docker container
- ⚡ **Power:** ~4 W, about ₹15–20 a month

## 📂 Repos

- Most repos are private 🔒 because they hold server config, but their deploy status is public above
- Public repos are open for anyone to use or learn from

## 🤝 Contributing

Issues and ideas are welcome on any public repo.

<div align="center">
<sub>Built and hosted at home on an old laptop ⚡</sub>
</div>
