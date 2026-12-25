<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header_dark.png">
    <img src="assets/header_light.png" alt="ForgeMiner">
  </picture>
</p>

<p align="center"><b>A fast, native NVIDIA and AMD GPU miner — Pearl (PRL), QubitCoin (QTC), KawPow (Ravencoin, Quai, Neurai), Cryptix (CYTX), BTX (btx.dev), Xelis (XEL), Conflux (CFX), NOID (Parano1d), Quantus (QTC), Compute Substrate (CSD), Zano (ZANO), Proxima (PROX), NEB, Parallax (LAX), z0 (Z0) and Tenrai (TRAI)</b></p>

<p align="center">
  <a href="https://github.com/0xHashRaptor/ForgeMiner/releases"><img src="assets/badge_version.svg" alt="version 2.3.0"></a>
  <a href="#download"><img src="assets/badge_platform.svg" alt="platform: Windows | Linux | HiveOS | Docker"></a>
  <a href="#supported-gpus"><img src="assets/badge_gpu.svg" alt="GPU: NVIDIA Pascal–RTX 50 + CMP | AMD RX 400–9000"></a>
</p>
<p align="center">
  <a href="https://forgeminer.org"><img src="assets/badge_site.svg" alt="site: forgeminer.org"></a>
  <a href="https://t.me/ForgeMiner"><img src="assets/badge_telegram.svg" alt="Telegram: Releases"></a>
  <a href="https://discord.gg/CyU6ASQWSy"><img src="assets/badge_discord.svg" alt="Discord: Community"></a>
</p>

---

## Contents

- [Overview](#overview)
- [Download](#download)
- [Quick start](#quick-start)
- [Coins & dev fee](#coins--dev-fee)
- [Features](#features)
- [Options](#options)
- [When a card fails](#when-a-card-fails)
- [Monitoring API](#monitoring-api)
- [CMP hardware unlock (Linux)](#cmp-hardware-unlock-linux)
- [Supported GPUs](#supported-gpus)
- [Resources](#resources)

---

## Overview

ForgeMiner is a high-performance, fully native NVIDIA and AMD GPU miner. It talks to NVIDIA cards directly through the CUDA Driver API and to AMD Radeon through OpenCL — no Python, no WSL, no extra runtimes — so it starts instantly and runs lean even on low-spec rigs. It mines **Pearl (PRL)**, **QubitCoin (QTC)**, **KawPow** (Ravencoin RVN, Quai QUAI, Neurai XNA), **Cryptix (CYTX)**, **BTX (btx.dev)**, **Xelis (XEL)**, **Conflux (CFX)**, **NOID (Parano1d)**, **Quantus (QTC)**, **Compute Substrate (CSD)**, **Zano (ZANO)**, **Proxima (PROX)**, **NEB**, **Parallax (LAX)**, **z0 (Z0)** and **Tenrai (TRAI)** from a single binary — pick the coin with one flag — and more coins are on the way. NVIDIA and AMD cards mine side by side in one rig.

Every algorithm ships a separate per-architecture build for each supported card, auto-selected at launch, so each GPU runs at its peak. Rigs with CMP 40HX, 50HX, 70HX or 90HX get built-in hardware unlock on Linux via one command, on any kernel — see [CMP hardware unlock](#cmp-hardware-unlock-linux).

Website: **[forgeminer.org](https://forgeminer.org)** · ForgeMiner is closed-source; releases are published here and announced on [Telegram](https://t.me/ForgeMiner) and [Discord](https://discord.gg/CyU6ASQWSy).

<!-- Tip: drop a dashboard screenshot here for instant credibility, e.g. -->
<!-- <p align="center"><img src="assets/dashboard.png" width="720" alt="ForgeMiner live dashboard"></p> -->

---

## Download

Grab the latest build from the [**Releases**](https://github.com/0xHashRaptor/ForgeMiner/releases) page:

| Platform | Package |
|---|---|
| Windows | `ForgeMiner-<version>-windows.zip` |
| Windows, with an app | `ForgeMinerStudio-<version>-windows.zip` from [ForgeMiner Studio](https://github.com/0xHashRaptor/ForgeMinerStudio/releases): `forge.exe` of the same version plus `ForgeMinerStudio.exe` — coin, pool and wallet in a window, every card live, overclock with or without mining |
| Linux | `ForgeMiner-<version>-linux.tar.gz` (glibc 2.17+) |
| HiveOS | `ForgeMiner-<version>.tar.gz` — the flight sheet's installation URL |
| Docker | `docker pull hashraptor/forge` (tags `:latest` and the version; NVIDIA only) |

---

## Quick start

### Windows
1. Download and unpack the Windows release.
2. Open the `.bat` for your coin/pool/region and set your wallet and worker. There is one folder per coin, 318 ready-made launchers in all (`-SSL` = encrypted connection):
   - `Pearl (PRL)\` — 55: HeroMiners, Kryptex, LuckyPool, Peryn, BaikalMine, 2Miners, AlphaPool, K1Pool, Pearlhash, AethelBlock, Suprnova
   - `Ravencoin (RVN)\` — 25 · `Quai (QUAI)\` — 22 · `Neurai (XNA)\` — 5
   - `Conflux (CFX)\` — 14 · `Xelis (XEL)\` — 19
   - `Quantus (QTC)\` — 30 · `z0 (Z0)\` — 10 · `QubitCoin (QTC)\` — 14 · `NOID (Parano1d)\` — 20 · `Zano (ZANO)\` — 11 · `Compute Substrate (CSD)\` — 2 · `Cryptix (CYTX)\` — 2 · `BTX\` — 1
   - `Proxima (PROX)\` — 28: InnovLab, K1Pool, HimPool, Suprnova, ProximaMine, CryoPool, LuckyPool
   - `NEB\` — 44: InnovLab, K1Pool, Suprnova, AethelBlock, CryoPool, LuckyPool, 2Miners, Pearlhash, HeroMiners, BaikalMine, HimPool
   - `Parallax (LAX)\` — 7: Rplant, CoolPool
   - `Tenrai (TRAI)\` — 9: AriaPool, InnovLab, Suprnova, Tenrai
3. Double-click to start. Run as Administrator to apply the built-in overclock. AMD cards use the same `.bat` files.

### Linux
```bash
chmod +x forge
# Pearl
./forge --algorithm pearlhash --wallet YOUR_PRL_WALLET --pool de.pearl.herominers.com:1200 --worker rig01
# QubitCoin
./forge --algorithm qhash --wallet YOUR_QTC_WALLET --pool ru.luckypool.io:8610 --worker rig01
# KawPow — RVN / QUAI (coin auto-detected from the pool) or XNA (set --coin xna)
./forge --algorithm kawpow --wallet YOUR_RVN_WALLET --pool rvn.kryptex.network:7031 --worker rig01
# Cryptix
./forge --algorithm cryptix --wallet YOUR_CYTX_WALLET --pool cytx.baikalmine.com:9010 --worker rig01
# BTX — btx-pool.com (LuckyPool no longer serves BTX)
./forge --algorithm btx --wallet YOUR_BTX_WALLET --pool btx-pool.com:3334 --worker rig01
# Xelis
./forge --algorithm xelis --wallet YOUR_XEL_WALLET --pool xel.kryptex.network:7019 --worker rig01
# Conflux (needs more than 8 GB of VRAM; see the note under the table below)
./forge --algorithm cfx --wallet YOUR_CFX_WALLET --pool de.conflux.herominers.com:1170 --worker rig01
# Quantus (GTX 10-series and newer, Tesla V100 included, AMD RX 400 and newer; not the CMP 170HX. Not QubitCoin, which also uses the ticker QTC)
./forge --algorithm quantus --wallet YOUR_QUANTUS_WALLET --pool de.quantus.herominers.com:1155 --worker rig01
# z0 (merged mined with Quantus, the same cards; the wallet is the short z01... address of 62 characters from z0 Wallet, HimPool takes a new one right away)
./forge --algorithm z0 --wallet YOUR_Z0_SHORT_ADDRESS --pool eu.himpool.com:1582 --worker rig01
# NOID (GTX 10-series and newer, Tesla V100 included, AMD RX 400 and newer; not the CMP 170HX)
./forge --algorithm noid --wallet YOUR_NOID_WALLET --pool stratum+ssl://eu2.innovlab.cc:19601 --worker rig01
# Compute Substrate
./forge --algorithm csd --wallet YOUR_CSD_WALLET --pool csd-eu.lproute.com:8760 --worker rig01
# Zano
./forge --algorithm zano --wallet YOUR_ZANO_WALLET --pool zano.luckypool.io:8866 --worker rig01
# Proxima (InnovLab: your 64-character PROX address; K1Pool: your K1Pool account Kr... or a PROX address)
./forge --algorithm prox --wallet YOUR_PROX_ADDRESS --pool stratum+ssl://eu3.innovlab.cc:19701 --worker rig01
# NEB (its dataset file neb-datasets.bin comes in the package; missing, it is downloaded once)
./forge --algorithm neb --wallet YOUR_NEB_ADDRESS --pool neb.innovlab.cc:4370 --worker rig01
# Parallax (LAX): your Parallax address, 0x and 40 hex digits
./forge --algorithm xhash --wallet YOUR_LAX_WALLET --pool stratum-eu.rplant.xyz:7159 --worker rig01
# Tenrai (TRAI): your trai1... address; every Tenrai pool takes TLS only, so host:port is enough
./forge --algorithm tenq --wallet YOUR_TRAI_ADDRESS --pool trai.ariabrain.com:28741 --worker rig01
```

The Linux binary is built against **glibc 2.17**, so it runs on anything from CentOS 7 / Ubuntu 14.04 upwards — no CUDA toolkit, no extra libraries, just the NVIDIA driver. AMD cards need the amdgpu driver and AMD's OpenCL runtime (ROCm; HiveOS has both), and the miner run as root or by a user in the `render` group. Add `--api-bind 0.0.0.0:7777` to any of the commands above and open `http://<rig>:7777` for the built-in dashboard.

### Docker
```bash
docker pull hashraptor/forge
docker run --rm --gpus all hashraptor/forge \
  --algorithm pearlhash --wallet YOUR_PRL_WALLET --worker rig01 --pool de.pearl.herominers.com:1200
# dashboard: add -p 7777:7777 and --api-bind 0.0.0.0:7777
```
The Docker image is for NVIDIA cards.

### HiveOS
ForgeMiner is also in HiveOS's built-in miner list; new versions appear there once HiveOS packages them. To get every release on day one, use a custom miner flight sheet — installation URL `https://github.com/0xHashRaptor/ForgeMiner/releases/download/v<version>/ForgeMiner-<version>.tar.gz` (e.g. `v1.8.5/ForgeMiner-1.8.5.tar.gz`), wallet template `%WAL%.%WORKER_NAME%`.

**To upgrade, change the version in that URL** (both places) and update the flight sheet — every rig on it reinstalls. HiveOS installs a custom miner once per URL: with an unchanged URL it reports *Already installed* and keeps the old version. Rigs set up with the old `.../releases/latest/download/ForgeMiner.tar.gz` link stay on the release they first installed; switch them to the versioned URL, or run `custom-get https://github.com/0xHashRaptor/ForgeMiner/releases/latest/download/ForgeMiner.tar.gz -f` on the rig and restart the miner.

*Extra config* accepts **both** forms, one per line, and you can mix them:

```
FORGE_ALGO=xelis            # or pearlhash / qhash / kawpow / cryptix / btx / cfx / noid / quantus / z0 / csd / zano / prox / neb / xhash / tenq
FORGE_COIN=xna              # KawPow only: rvn | quai | xna
--gpu 0,1,3                 # mine only these cards
--kernel 2                  # Pearl, RTX 50: the lower-power kernel (default 1 = the fastest)
FORGE_AMD=1                 # AMD cards only (FORGE_AMD=0: NVIDIA cards only)
--cclk 1500 --moff 1000     # overclock: also --coff / --mclk / --plimit
--vddoff -50                # core voltage offset, mV: AMD, NVIDIA RTX 20-50 on Linux and Windows (also --vddc)
--fan 70                    # or --fan-curve 45:30,60:55,70:75,80:100
--proxy socks5://host:port  # every pool connection through a proxy
--cmp-install               # unlock any CMP 40HX/50HX/70HX/90HX on the rig (safe to leave in permanently)
--temp-limit 80 --temp-resume 70   # pause a card on overheat, resume once it cools
--watchdog restart          # a card that hangs without an error: start the miner again
--watchdog reboot           # or reboot the rig, also for a card the driver has lost
--ai-tuner eco              # tune each card's overclock by measuring it (CMP, GTX 10/16, RTX 20-50)
--ru                        # HiveOS dashboard messages in Russian
```

Hashrate, temperatures and shares appear in the HiveOS dashboard on their own — no extra flag needed. Add `--api-bind 0.0.0.0:7777` only if you also want the miner's own web dashboard.

Ready-made flight sheets: **[forgeminer.org/#flightsheets](https://forgeminer.org/#flightsheets)**.

---

## Coins & dev fee

| Coin | `--algorithm` | Pools (ready-made `.bat` in the release) | Dev fee |
|------|---------------|-------------------------------------------|:------:|
| Cryptix (CYTX) | `cryptix` | BaikalMine · CryptixNetwork | 2% |
| BTX (btx.dev) | `btx` | btx-pool.com | 2% |
| Parallax (LAX) | `xhash` | Rplant · CoolPool | 2% |
| Conflux (CFX) | `cfx` | HeroMiners · Kryptex | 1.5% |
| Pearl (PRL) | `pearlhash` | HeroMiners · Kryptex · BaikalMine · LuckyPool · Peryn · 2Miners · AlphaPool · K1Pool · Pearlhash · AethelBlock · Suprnova | 1% |
| Quantus (QTC) | `quantus` | HeroMiners · Kryptex · LuckyPool · BaikalMine · K1Pool · AethelBlock · AlphaPool · Suprnova | 1% |
| z0 (Z0) | `z0` | HimPool · InnovLab | 1% |
| NOID (Parano1d) | `noid` | InnovLab · LuckyPool · Suprnova · HeroMiners | 1% |
| Compute Substrate (CSD) | `csd` | LuckyPool | 1% |
| QubitCoin (QTC) | `qhash` | LuckyPool · K1Pool · HeroMiners · Suprnova | 1% |
| Xelis (XEL) | `xelis` | Kryptex · HeroMiners · K1Pool · Suprnova | 1% |
| Proxima (PROX) | `prox` | InnovLab · K1Pool · HimPool · Suprnova · ProximaMine · CryoPool · LuckyPool | 1% |
| NEB | `neb` | InnovLab · K1Pool · Suprnova · AethelBlock · CryoPool · LuckyPool · 2Miners · Pearlhash · HeroMiners · BaikalMine · HimPool | 1% |
| Tenrai (TRAI) | `tenq` | AriaPool · InnovLab · Suprnova · Tenrai | 1% |
| Ravencoin (RVN) | `kawpow` | Kryptex · HeroMiners · 2Miners · RavenMiner · K1Pool · AethelBlock · Suprnova | 0.7% |
| Quai (QUAI) | `kawpow` `--coin quai` | HeroMiners · Kryptex · K1Pool · AlphaPool | 0.7% |
| Neurai (XNA) | `kawpow` `--coin xna` | 2Miners · Vipor · AethelBlock | 0.7% |
| Zano (ZANO) | `zano` | LuckyPool · K1Pool · AethelBlock · HeroMiners | 0.7% |

Conflux needs about **9.4 GB of video memory** (an 8.7 GiB dataset), and that requirement grows slowly as the chain
advances: 8 GB cards cannot mine it, 10 GB is tight, 11 GB and up is fine. The miner checks
your card at startup and says so with the actual numbers rather than failing partway through.

NOID runs from the GTX 10-series (Pascal) up, Tesla V100 included, and on AMD RX 400 and newer. The CMP 170HX
stays idle and says so once, while the rest of the rig mines it.
Proxima runs from the GTX 10-series up (an image for the Tesla P100 too) and on AMD RX 400 and
newer, RX Vega included; on InnovLab, HimPool, Suprnova, ProximaMine, CryoPool and LuckyPool the wallet is your 64-character PROX address, on K1Pool your K1Pool account (Kr...) or a PROX address.
NEB: the wallet is your NEB address (neb1...), on K1Pool your K1Pool account (Kr...). NEB reads its dataset file `neb-datasets.bin`
(16 MB, in every release package next to the miner); when it is missing, the miner downloads it once and checks it.
Parallax: the wallet is your Parallax address, 0x and 40 hex digits (Parallax Wallet, or MetaMask and others with the Parallax network, chain ID 2110). Parallax runs on the GTX 10-series and newer and on AMD RX 400 and newer.
Tenrai: the wallet is your Tenrai address (trai1..., lowercase). Every Tenrai pool takes TLS only, so host:port is enough. Tenrai runs on the GTX 10-series and newer, the CMP 30HX to 90HX included, and on AMD RX 400 and newer, RX Vega included; its dataset takes 2 GB of the card's memory, and the miner needs about 2.3 GB free.
K1Pool logs in with your K1Pool account (Kr...) on every coin it runs.

The dev fee is interleaved (no graph dips) and verifiable on your pool. *More algorithms are on the way.*

---

## Features

- **Multiple coins, one binary** — Pearl, QubitCoin, KawPow (RVN / QUAI / XNA), Cryptix, BTX, Xelis, Conflux, NOID, Quantus, Compute Substrate, Zano, Proxima, NEB, Parallax, z0 or Tenrai; select with `--algorithm`.
- **Architecture-tuned kernels** — a dedicated kernel per GPU generation (Pascal / Volta / Turing / Ampere / Ada / Blackwell, AMD RDNA 1–4), auto-selected at launch.
- **NVIDIA and AMD in one rig** — Radeon RX 400 / 500, RX Vega and RX 5000 / 6000 / 7000 / 9000 mine every coin except BTX with the same command lines, on Linux / HiveOS and Windows. A mixed rig runs in one ForgeMiner: NVIDIA cards are numbered first, then AMD.
- **CMP 40HX / 50HX / 70HX / 90HX hardware unlock (Linux)** — one embedded command unlocks any of these cards from the stock throttled hashrate to full speed; no external scripts, no exact kernel requirement (driver 610.43.03 still required).
- **Native and lightweight** — direct CUDA Driver API on NVIDIA, OpenCL on AMD, near-zero CPU load; no Python, WSL or extra runtimes. Starts in a second, runs on weak hosts and many-GPU boxes.
- **Efficient on crowded rigs** — keeps the GPUs fed even with many cards on a weak CPU, several miner instances or slow x1 risers.
- **One self-contained binary** — everything embedded; no CUDA runtime or loose kernel files to manage. Even KawPow ships as a single executable.
- **Built-in overclocking & fan control** — lock clocks, apply offsets, set a power limit and drive fans straight from the miner — a different OC per card on mixed rigs, and the core voltage on AMD and NVIDIA. No third-party tool.
- **AI tuner** — `--ai-tuner` finds each card's best overclock by mining and measuring it (the most hash per watt, or the most hash), saves it and keeps an eye on it; CMP, GTX 10 / 16 and RTX 20–50 on Linux and Windows.
- **Overclock one card while the rest mine** — `--oc-live` changes the clocks or the power limit of one card on the running miner; the other cards and the counters carry on.
- **NEB dual mining** — NEB and a second coin on the same cards, each card's time split between them (`--algorithm1`, `--dual-split`).
- **Know which card stopped the rig** — a card that faults mines in a process of its own so the rest keep going; `--crash-report` and the HiveOS message list name the card that froze or restarted the rig (`--ru` for Russian).
- **Temperature protection** — `--temp-limit` / `--temp-resume` pause a card automatically if its core overheats, and resume once it cools back down; `--mem-temp-limit` / `--mem-temp-resume` do the same for the memory on cards that report it.
- **Mining on a PC people use** — `--gpu-usage 70` keeps each card busy only 70 % of the time and leaves the rest to other programs, so video and light games stay smooth while it mines; the hashrate is lower by as much. `--vram-limit 2` keeps the miner under 2 GB of video memory on a card, so games keep the rest (Pearl mines a smaller batch, Xelis fewer nonces at once). One value for every card, or a list in the order of `--gpu`.
- **Multi-pool with fail-over** — standard Stratum for every coin. An encrypted pool is detected on its own, so a bare `host:port` works whether the pool speaks TLS or not; list several addresses through a comma and the miner moves to the next one when a pool drops. `--proxy` sends every connection through SOCKS5 or HTTP.
- **Live dashboard & API** — the per-card table stays pinned at the top with the log scrolling underneath (press `L` for the classic view). Per-GPU hashrate, temps (incl. VRAM on Windows), clocks, fans, power and shares, plus a delivery figure showing how much of the hashrate the pool actually credits — and JSON, Prometheus and Claymore-compatible endpoints. With `--api-control` scripts can pause and resume the cards without dropping the pool connection.
- **Looks after itself** — a card that fails is started again while the others keep mining, a dropped or silent pool is reconnected, and a card that hangs without any error is reported (`--watchdog restart` starts the miner again, `--watchdog reboot` reboots the rig). See [When a card fails](#when-a-card-fails).
- **HiveOS ready** — drops straight into a custom-miner slot.

---

## Options

Most command-line flags have a `FORGE_*` environment-variable twin — handy for HiveOS *Extra config* and `.bat` files.

| Flag | Env | Description |
|------|-----|-------------|
| `--algorithm` | `FORGE_ALGO` | `pearlhash`, `qhash`, `kawpow`, `cryptix`, `btx`, `xelis`, `cfx`, `noid`, `quantus`, `csd` (Compute Substrate), `zano`, `prox` (Proxima), `neb` (NEB), `xhash` (Parallax), `z0` (z0, merged mined with Quantus) or `tenq` (Tenrai) (`qhash` = QubitCoin, `quantus` = Quantus — both use the ticker QTC). |
| `--algorithm1` | — | Dual mining with `--algorithm neb`: a second coin on the same cards, with its own `--pool1` / `--wallet1` / `--worker1` (and `--cclk1` … `--plimit1` clocks). Each card's time is shared between NEB and the second coin, so the two hashrates together make up one card's time. |
| `--dual-split` | — | NEB's share of each card's time in percent, `10`–`90` (default `50`); the rest goes to `--algorithm1`. |
| `--coin` | `FORGE_COIN` | KawPow coin: `rvn`, `quai` or `xna` (auto-detected from the pool; set explicitly for Neurai / Vipor). |
| `--pool` | `FORGE_POOL` | Pool `host:port`. TLS is detected automatically — prefix with `ssl://` only to force it. Comma-separate several for fail-over. |
| `--wallet` | `FORGE_WALLET` | Payout wallet address. |
| `--worker` | `FORGE_WORKER` | Worker / rig name. |
| `--password` | `FORGE_PASS` | Pool password (usually `x`); some pools read settings from it, such as the payout mode or difficulty. |
| `--gpu` | `FORGE_GPU` | Mine only these indices, e.g. `0,1,2,6` (NVIDIA first in `nvidia-smi` order, then AMD in PCI bus order). |
| — | `FORGE_AMD` | `1` = mine on the AMD cards only, `0` = on the NVIDIA cards only. Both by default. |
| `--kernel` | `FORGE_KERNEL` | Pearl on the RTX 50 series: `1` (default) is the fastest kernel; `2` draws about 2% less board power for about 1% less hashrate. Both need NVIDIA driver 580 or newer. Every other card has one Pearl kernel and ignores the option. |
| `--proxy` | `FORGE_PROXY` | Every pool connection — backups and dev fee included — through a proxy: `socks5://[user:pass@]host:port` (the proxy resolves pool names) or `http://[user:pass@]host:port` (CONNECT). |
| `--temp-limit` | `FORGE_TEMP_LIMIT` | Pause a card automatically once its core hits this temperature (°C). |
| `--temp-resume` | `FORGE_TEMP_RESUME` | Resume a paused card once its core cools to this temperature (°C; default: the limit minus 8). |
| `--mem-temp-limit` | `FORGE_MEM_TEMP_LIMIT` | The same for the memory temperature, on cards that report one (Windows; GDDR6X / GDDR7 boards). |
| `--mem-temp-resume` | `FORGE_MEM_TEMP_RESUME` | Resume once the memory cools to this temperature (°C; default: the limit minus 8). |
| `--gpu-usage` | `FORGE_GPU_USAGE` | Mine this share of the time (1–99 %) and leave the rest of the GPU to other programs, e.g. `70`; the hashrate is lower by as much. A list maps to `--gpu` order, `*` leaves a card at full use. `--ai-tuner` tunes at full use. |
| `--vram-limit` | `FORGE_VRAM_LIMIT` | The most video memory the miner may take on a card, in GB, e.g. `2`: Pearl mines a smaller batch and Xelis fewer nonces at once to stay under it; a coin whose memory the coin itself sets (a DAG, a dataset) takes what it needs. A list maps to `--gpu` order, `*` = no limit. |
| `--oc-delay` | `FORGE_OC_DELAY` | Delay applying overclock by N seconds after startup. |
| `--tls` | `FORGE_TLS` | Force TLS on (`--tls`) or off (`--tls false`) for every pool. Usually not needed — TLS is detected on its own; an `ssl://` prefix on one address overrides it. |
| `--no-color` / `--plain` | `FORGE_NO_COLOR` (or `NO_COLOR`) | ASCII-only output without colours; switched on by itself when there is no console (PSEXEC, a pipe, cron). |
| `--log` | `FORGE_LOG` | Also write the scrolling output to a file (tables included, colours stripped). Off by default; appends. |
| `--v1-tui` | — | Start in the classic scrolling view instead of the pinned dashboard. `L` switches between them at any time. |
| `--crash-report` | — | Which card stopped the rig: what became of the last runs (a frozen or restarted rig, a killed miner) and the first card that reported an error before it, with the GPU errors the driver logged. The miner keeps a journal of its runs for this and says the same at the next start (Linux: root reads the kernel log). `FORGE_GPU_WATCH=0` keeps no journal. |
| `--no-hive-msg` | `FORGE_HIVE_MSG=0` | HiveOS: send nothing to the rig's message list in the dashboard. By default the miner posts there the overclock each card took or refused, the CMP unlock, a card that stopped, came back, fell off the bus or overheated, the card that took the rig down and why the miner stopped. |
| `--ru` | `FORGE_LANG=ru` | The HiveOS dashboard messages and `--crash-report` in Russian (also `--lang ru`); the miner's own log stays in English. |
| `--no-isolate` | — | Every card in one process. By default a card that faulted (an Xid, a CUDA illegal access) mines in a process of its own for a day, so that its next fault does not stop the other cards. |
| `--watchdog` | `FORGE_WATCHDOG` | What to do when a card should be mining but gives no work back for 10 minutes and the driver reports no error: `warn` (default: the log and the HiveOS message list), `restart` (start the miner again), `reboot` (reboot the rig; also for a card the driver has lost, off the PCIe bus, which nothing else brings back: at most 3 times in 24 hours, and no more over a card that 2 reboots have not brought back. Linux: run as root; Windows: after a minute's notice. Outside HiveOS the miner has to start with the system), `exit` (end it, for a script or a service around it), `off`. |
| `--watchdog-time` | `FORGE_WATCHDOG_TIME` | After how many minutes, 3–1440 (default 10). |
| `--api-control` | `FORGE_API_CONTROL=1` | Let scripts pause and resume mining over the [API](#pause-and-resume). Off by default. |
| `--api-token` | `FORGE_API_TOKEN` | The secret the control asks for; required when the API is bound to an address other machines can reach. |
| `--cmp-driver` | — | Linux: download, check and install NVIDIA 610.43.03, the driver the CMP unlock is built against (HiveOS: through its own driver update), then reboot. |
| `--cmp-unlock-v2` | — | Linux: unlock every CMP 40HX / 50HX / 70HX / 90HX of the rig in one boot, on the driver the rig already has (see [below](#cmp-hardware-unlock-linux)). |
| `--cmp-install` | — | Linux: install hardware unlock for CMP 40HX / 50HX / 70HX / 90HX (see [below](#cmp-hardware-unlock-linux)). |
| `--cmp-verify` | — | Linux: print live unlock status per CMP card. |
| `--cmp-rollback` | — | Linux: undo the unlock, restore the previous driver. |
| — | `FORGE_LOWVRAM` | Low-VRAM mode for 8 GB cards (Pearl). Auto by default. |

<details>
<summary><b>Overclocking &amp; fan control</b></summary>

> ForgeMiner is core-clock bound and memory-light — push the core high, leave memory low. Overclocking needs root (Linux/HiveOS) or Administrator (Windows). Each flag takes one value, or a comma list mapped to `--gpu`. Put `*` in a list to leave that card untouched.

| Flag | Env | Description |
|------|-----|-------------|
| `--cclk` | `FORGE_CCLK` | Lock core clock (MHz). |
| `--cclk-mode 1` | `FORGE_CCLK_MODE` | NVIDIA RTX 20 and newer: hold the `--cclk` clock in the driver's second way, which NVIDIA made for more work per watt; a driver without it locks the clock as usual. |
| `--coff` | `FORGE_COFF` | Core clock offset (MHz, +/−); it goes on a working card in steps. On Windows the card's own voltage curve (Afterburner) is kept with `--coff`, `--moff` and `--ai-tuner`. |
| `--mclk` | `FORGE_MCLK` | Lock memory clock (MHz). On GTX 10 / 16, RTX 20 and CMP any clock the card lists (`810` keeps Quantus and NOID at full hashrate for less power); a clock the card does not list is refused with the list. On Linux `405` also holds on the RTX 20 / 30 / 40 / 50 (driver 595 or newer; an older driver is tried too), and `5000` / `810` / `405` on the CMP 90HX and CMP 50HX. On Windows `405` and `810` hold on the RTX 40 / 50 on any recent driver; a monitor above 144 Hz on the mining card is turned down to 144 Hz for the run (see `--keep-display-rate`); while the desktop on that card is in use the memory runs at full speed and goes down again when the screen is idle (see `--keep-mclk`). `0` leaves the card's memory clock as it is. On exit the memory goes back to what it was, including a clock set in HiveOS; after a crash it is put back at the next start. Pearl on the CMP 50HX needs fast memory. AMD RX 7000 on Linux can hang with a memory clock under its own and an RX 9000 does not take every one, so forge holds the memory in the nearest of the card's own states instead, at idle too: `900` on an RX 7700 XT is 772, `1075` stays at its own 1125. |
| `--moff` | `FORGE_MOFF` | Memory clock offset (MHz, +/−). |
| `--dag-reset-mclock on` | `FORGE_DAG_RESET_MCLOCK` | NVIDIA: take the memory offset off for the seconds a DAG is built (KawPow, Zano, Conflux) and put it back after: a memory at the edge of its overclock can write a wrong piece of the DAG, which costs shares until the next epoch. |
| `--plimit` | `FORGE_PLIMIT` | Power limit (Watts). On AMD also a signed percent of the card's own limit (`-10`); on Windows AMD takes only the percent. |
| `--vddoff` | — | Core voltage offset (mV, signed; alias `--vo`): AMD RX 6000 / 7000 / 9000, NVIDIA RTX 20 / 30 / 40 / 50 on Linux and Windows. A request the card does not apply — for example one smaller than its voltage step — is put back and marked not applied (yellow in `Volt`); the card keeps mining. |
| `--vddc` | — | Core voltage (mV; alias `--vcore`): AMD RX 5000, on Linux also RX 400 / 500 and Vega, on Windows also RX 6000 (RX 6000 on Linux and RX 7000 / 9000 take only the offset, `--vddoff`; an RX 5000 needs 20–30 mV more on KawPow than on Pearl), NVIDIA RTX 20 / 30 / 40 / 50 on Linux and Windows (on Windows the RTX 40 takes only the offset). `--voltage-info --gpu <list>` shows what a card offers; after a hard kill the next start puts the voltage and the memory back by itself (`--voltage-recover` does the same by hand). |
| `--socvdd` · `--socclk` | `FORGE_SOCVDD` · `FORGE_SOCCLK` | AMD on Linux: highest SoC voltage (mV; RX 5000 / 6000) and SoC clock (MHz; Vega, RX 5000 / 6000). It is watts on every coin: an RX 6700 XT does as much with `875` as with its own 1150. Leave it alone with the memory over the clock the card came with: at 1075 MHz and 925 mV that card dropped off the bus and the rig hung. |
| `--fclk` | `FORGE_FCLK` | RX 7000 on Linux: highest clock of the fabric between the core and the memory (MHz), by the card's own states: an RX 7700 XT has 601, 1000, 1200, 1600 and up to 2301. Most coins need less than the driver gives it: fewer watts at the same rate. |
| `--mvddc` · `--vddci` | `FORGE_MVDDC` · `FORGE_VDDCI` | AMD on Linux: memory voltage (mV; alias `--mvdd`; RX 400 / 500, Vega, RX 5000 / 6000) and memory controller voltage (mV; RX 400 / 500, RX 5000 / 6000). |
| `--vmin` | `FORGE_VMIN` | RX 5000 / 6000 on Linux: the voltage the core never goes under (mV, 700–1000). An RX 6000 stands at about 860 mV under load however slow its clock is; with a lower `--cclk` and `--vmin 750` it goes as low as that clock allows, for fewer watts at the same rate on a coin that waits for the memory. Such a card is restarted for it once after each boot of the rig, as the miner starts (a few seconds; needs root and nothing else running on the AMD cards). An RX 5000 takes a `--vddc` under its own 750 mV only with it. |
| `--mstate` | `FORGE_MSTATE` | AMD on Linux: hold the memory in one of its states, `0` = the lowest (not on Vega). For coins that live off the core: fewer watts at the same rate. `auto` lets the driver choose, where HiveOS holds an overclocked card at the top one: the right value for an RX 400 / 500, which can hang when held in state 0 on a coin that uses its memory. |
| `--cstate` · `--aggressive 1` | `FORGE_CSTATE` · `FORGE_AGGRESSIVE` | RX 400 / 500 on Linux: hold the core in one state · put the core clock and voltage on every core state. |
| `--tref` · `--mtiming` | `FORGE_TREF` · `FORGE_MTIMING` | AMD memory timings on Linux: RX 400 / 500, Vega 56 / 64. `--tref 20` sets the refresh interval, `--mtiming ref=20:rfc=95` any timing by name. On while the memory works at its full clock; the card's own come back when the miner exits. Too long an interval gives wrong results, too tight a timing can hang the card. |
| `--fan` | `FORGE_FAN` | Fixed fan speed (%). |
| `--fan-curve` | `FORGE_FANCURVE` | Temperature→speed curve, e.g. `45:30,60:55,70:75,80:100`; one curve per card split by `/` in `--gpu` order, `*` leaves a card to the driver (NVIDIA, and AMD on Linux). |
| `--fan-target` | `FORGE_FAN_TARGET` | Hold the core at this temperature (°C), NVIDIA, and AMD on Linux: the fan goes as fast as that takes. |
| `--fan-target-mem` | `FORGE_FAN_TARGET_MEM` | Hold the memory at this temperature (°C) on cards that report one; the core stays at 75 °C or at `--fan-target`. |
| `--oc-keep` | `FORGE_OC_KEEP=1` | Leave the overclock on the cards when the miner exits. |
| `--oc-reset` | — | Put the cards back to stock (default power limit, clock locks released, offsets 0) and exit — after a crash or a hard kill. With `--gpu` only those cards. |
| `--oc-live` | — | Change the overclock of the running miner card by card while it mines: `forge --oc-live --gpu 3 --coff 250` sets GPU 3 and every other card keeps mining (no restart, the counters keep going). Takes `--cclk`, `--coff`, `--moff`, `--plimit` (on NVIDIA also `--cclk-mode`; on AMD also the voltages, `--socclk`, `--fclk`, `--mstate`, `--cstate`, `--aggressive` and the memory timings) as lists in `--gpu` order; `--mclk` stays as the miner started it. HiveOS: run it in the rig's shell or with *Run command*, and put the values you keep into the flight sheet for the next start. `--pid N` picks one miner when several run. |
| `--ai-tuner [eco\|hash]` | — | NVIDIA CMP 30HX / 40HX / 50HX / 70HX / 90HX, GTX 10 / 16 and RTX 20–50 on Linux and Windows; AMD RX 400 / 500, Vega 56 / 64 and RX 5000–9000 on Linux: finds the best overclock by mining and measuring — memory clock, core lock and offset, power limit, voltage — then mines with it; the result is saved and used at the next start, and checked again after a driver or miner update. `eco` (default): the most hash per watt; `hash`: the most hash within the power the card drew before. About 15 minutes; AMD cards are tuned one after another, about 20 minutes each, while the others mine. Ctrl+C at any time puts the card back. A list gives each card its own mode in `--gpu` order (`eco,*,hash`). What you set with `--mclk` / `--cclk` / `--coff` / `--vddoff` is kept; the power limit is only ever lowered. On a rig whose system sets the overclock again by itself (a service), stop that service while it tunes. A rig with both brands: the NVIDIA cards and the AMD cards are tuned in separate runs, `--gpu` with the numbers of one brand. Cards of the same model: what the first one came out with is tried on the others first, so each of them takes minutes. KawPow, Zano and NEB on AMD: what a card gives changes with every program of the coin, so the card that is tuned stays on one of them; what it finds after the chain has moved on is checked and not sent. The other cards mine as they are. |
| `--ai-tuner-loss` · `--ai-tuner-time` · `--ai-tuner-retune` · `--ai-tuner-push` | — | The hash the tuner may give up for efficiency (default 3 %) · the longest tuning run in minutes (default 15, on AMD about 20 for each card; 3–180) · tune again although a result is saved (what only may have been why a card or the rig failed is tried again too) · also take a CMP 30HX / 40HX past the core offset it has. |
| `--keep-display-rate` | `FORGE_KEEP_DISPLAY_RATE=1` | Windows RTX 40 / 50 with `--mclk 405` / `810`: leave the monitor refresh rate alone. By default a display above 144 Hz on the mining card is set to its highest rate at 144 Hz or below for the run (a faster one keeps the memory at full speed) and put back when the miner exits. |
| `--keep-mclk` | `FORGE_KEEP_MCLK=1` | Windows, `--mclk 405` / `810` on the card the monitor is plugged into: hold the memory clock while the desktop is in use too. By default the memory runs at full speed meanwhile and goes down again when the monitor is off or nothing moves on it: each redraw at a low memory clock stops the mining for a moment, up to a third of the hashrate. |

```text
# per-GPU (values map to --gpu order)
--gpu 0,1,2,6 --coff 300,250,300,200 --plimit 280,280,300,260

# * = leave that card alone: GPU 2 keeps its current clocks and automatic fan
--gpu 0,1,2,6 --cclk 1500,1500,*,1500 --fan 70,70,*,70
```
GeForce cards have a ~30% hardware fan floor; the driver's automatic control is restored on exit. AMD clocks, voltage, power limit and fans are put back on exit too (`--oc-keep` leaves the overclock on).
On a Linux that is not a mining OS (Ubuntu) AMD cards take an overclock only with `amdgpu.ppfeaturemask=0xffffffff` on the kernel command line; HiveOS has it on.
</details>

---

## When a card fails

Nothing to switch on, this is how the miner works by default:

- **A card reports an error** — it is started again by itself after a short wait (10 seconds, longer each time in a row, up to 10 minutes) while the other cards keep mining. If the driver refuses the card until the process ends, the miner restarts itself.
- **A card faults** (an Xid, a CUDA illegal access) — for a day it mines in a process of its own, so its next fault does not stop the others (`--no-isolate` turns this off).
- **A card falls off the PCIe bus** (Xid 79) — it stays down and the other cards keep mining; the miner does not restart for it, as only a reboot of the rig brings such a card back (`--watchdog reboot` does that).
- **The pool drops or goes silent** — the miner reconnects, or moves to the next address in the list; after a minute without a pool the cards rest until a job comes.
- **A card overheats** — with `--temp-limit` / `--mem-temp-limit` it pauses and resumes once it has cooled.
- **A card hangs without any error** — after 10 minutes without work from it the log and the HiveOS message list name the card. `--watchdog restart` restarts the miner then, `--watchdog reboot` reboots the rig, `--watchdog exit` ends it so that your own script or service can act, `--watchdog-time` changes the 10 minutes.
- **The whole rig froze or rebooted** — `forge --crash-report` names the card that failed first.

`--no-recover` turns the automatic restarts off.

---

## Monitoring API

Off by default and **read-only** unless you add `--api-control`, which lets scripts [pause and resume](#pause-and-resume) the cards. It can never change the pool, the wallet or the overclock.

```text
--api                    on 127.0.0.1:7777 (this machine only)
--api-bind 0.0.0.0:7777  on the LAN (watch from your phone / another PC)
```
On HiveOS set `FORGE_API=127.0.0.1:7777` in *Extra config*.

| Endpoint | Format | Use with |
|---|---|---|
| `GET /` | HTML | The web dashboard (total + per-GPU hashrate, temps, VRAM temp, clocks, fans, power, core voltage, shares, live graph; dark/light theme). |
| `GET /summary` | JSON | Grafana, bots, custom dashboards; per card also `voltage_mv` (NVIDIA and AMD on Linux; NVIDIA RTX 50 on Windows). |
| `GET /metrics` | Prometheus | Grafana dashboards and alerts. |
| `miner_getstat1` | Claymore | Awesome Miner and the wider monitoring ecosystem. |

> Keep the default `127.0.0.1` for local-only access; use `0.0.0.0` only behind your own router / firewall / VPN.

### Pause and resume

With `--api-control` (or `FORGE_API_CONTROL=1` in HiveOS *Extra config*) a script can stop the cards and start them again. The miner keeps running: the pool connection stays, the cards go idle within a moment and are back at full speed seconds after the resume.

```bash
curl -X POST http://127.0.0.1:7777/control -d '{"command":"pause"}'            # every card
curl -X POST http://127.0.0.1:7777/control -d '{"command":"resume"}'
curl -X POST http://127.0.0.1:7777/control -d '{"command":"pause","gpu":[0,2]}' # only GPU 0 and 2
curl "http://127.0.0.1:7777/control?pause=true"                                 # the same with a plain GET
curl "http://127.0.0.1:7777/control"                                            # what is paused now
```

The answer is JSON: `{"ok":true,"paused":[0,2],"mining":[1],"changed":[0,2]}`. `/summary` shows `paused` for the rig and for each card, `/metrics` has `forge_gpu_paused`.

To reach it from another machine, bind the API to the LAN **and** set a token; without one the control stays off there:

```bash
forge ... --api-bind 0.0.0.0:7777 --api-control --api-token <secret>
curl -X POST http://192.168.1.50:7777/control -H "Authorization: Bearer <secret>" -d '{"command":"pause"}'
```

A pause survives a restart the miner makes by itself, but not one by hand. If HiveOS's own hashrate watchdog is on, it sees a paused rig as 0 H/s and may restart it — turn it off or raise its time before a long pause.

---

## CMP hardware unlock (Linux)

CMP 40HX, 50HX, 70HX and 90HX ship with a hardware throttle that keeps their hashrate at a small fraction of what the chip can actually do.

**`sudo forge --cmp-unlock-v2`** (new in 2.1.3; the CMP 40HX since 2.1.4) unlocks every CMP 40HX, 50HX, 70HX and 90HX on the rig in one boot. It works on the regular NVIDIA driver the rig already has: no special driver to install, and the other cards of the rig keep working as before. Run it once from the rig's console (left in a flight sheet, it only prints a hint and mines as usual). The rig must boot in UEFI mode with Secure Boot off. The first run downloads about 80 MB of NVIDIA's own files (checked, then kept), so the rig needs internet for it.

| Command | What it does |
|---|---|
| `sudo forge --cmp-unlock-v2` | unlock every CMP 40HX / 50HX / 70HX / 90HX of the rig in one boot, reboot with 10-second cancel window |
| `sudo forge --cmp-unlock-v2 --no-reboot` | install only, you reboot the rig yourself |
| `sudo forge --cmp-unlock-v2-verify` | show what the one-boot unlock has installed |
| `sudo forge --cmp-unlock-v2-rollback` | remove the one-boot unlock, reboot |

The driver-module route is still there: forge can install a hardware-unlock helper directly on the rig — one command, one reboot, the card then runs at full speed. The helper is embedded in the miner binary; no external download, no manual steps.

Builds from source for whatever kernel the rig is actually running — no exact kernel version required (NVIDIA driver 610.43.03 is still required), tested clean across 10 different kernel versions. Only the detected CMP cards are touched; every other GPU on a mixed rig runs untouched. CMP 30HX is detected but never attempted — it's a permanent hardware limitation on that chip, not a bug or an oversight.

| Command | What it does |
|---|---|
| `sudo forge --cmp-driver` | download, check and install NVIDIA 610.43.03 (reboot afterwards) |
| `sudo forge --cmp-install` | install unlock helper, reboot with 10-second cancel window |
| `sudo forge --cmp-install --no-reboot` | install only, you reboot the rig yourself |
| `sudo forge --cmp-verify` | print live unlock status per CMP card |
| `sudo forge --cmp-rollback` | restore the previous driver from backup, reboot |

Safe to leave `--cmp-install` at the end of the flight-sheet command line permanently — if the unlock is already active, forge prints one line and drops straight into mining; on a rig without CMP cards (a flight sheet shared with other rigs) it prints one line and mines as usual. Full guide (verification, FAQ): **[wiki · CMP hardware unlock](https://github.com/0xHashRaptor/ForgeMiner/wiki/CMP-unlock)**.

---

## Supported GPUs

Kernels are tuned per architecture, so a whole generation is covered — desktop and laptop alike.

| Generation | Cards |
|---|---|
| **Blackwell** (RTX 50) | 5090 · 5080 · 5070 Ti · 5070 · 5060 Ti · 5060 · 50-series Laptop *(driver 580+)* |
| **Ada** (RTX 40) | 4090 · 4080 (S) · 4070 Ti (S) · 4070 (S) · 4060 Ti · 4060 · 40-series Laptop |
| **Ampere** (RTX 30) | 3090 Ti · 3090 · 3080 Ti · 3080 · 3070 Ti · 3070 · 3060 Ti · 3060 · 30-series Laptop |
| **Turing** (RTX 20) | 2080 Ti · 2080 (S) · 2070 (S) · 2060 (S) · 20-series Laptop *(driver 545+)* |
| **Turing** (GTX 16) | 1660 Ti · 1660 Super · 1660 · 1650 Super · 1650 · CMP 30HX — no tensor cores, Pearl runs the GTX 10 kernel |
| **Volta** | Tesla V100 |
| **Pascal** | GTX 10-series · P104-100 · P106 · P108 (8 GB mining cards) |
| **CMP** | 170HX · 90HX · 70HX · 50HX · 40HX · 30HX *(driver 545+)*. 40HX/50HX/70HX/90HX get built-in [hardware unlock](#cmp-hardware-unlock-linux) on Linux; 30HX is a permanent hardware limitation, never supported; 170HX needs a separate tool. |
| **AMD RDNA 4** (RX 9000) | 9070 XT · 9070 · 9060 XT *(recent driver; on HiveOS a current image)* |
| **AMD RDNA 3** (RX 7000) | 7900 XTX · 7900 XT · 7900 GRE · 7800 XT · 7700 XT · 7600 XT · 7600 |
| **AMD RDNA 2** (RX 6000) | 6950 XT · 6900 XT · 6800 XT · 6800 · 6750 XT · 6700 XT · 6700 · 6650 XT · 6600 XT · 6600 |
| **AMD RDNA 1** (RX 5000) | 5700 XT · 5700 · 5600 XT · 5500 XT |
| **AMD Vega** (GCN 5) | Vega 64 · Vega 56 *(no Conflux: 8 GB)* |
| **AMD Polaris** (RX 400 / 500) | 590 · 580 · 570 · 480 · 470 *(stock driver; no Conflux)* |

*Every coin runs on every listed generation, with these exceptions: **BTX** needs Volta (Tesla V100) or Turing (RTX 20 / CMP 40HX-70HX) and newer, not Pascal or the CMP 170HX; **Conflux** runs from Pascal up on cards with more than 8 GB (GTX 1080 Ti, Tesla V100, RTX 20 and newer), not on the CMP 170HX; **Quantus**, **z0**, **NOID** and **QubitCoin** run from Pascal (GTX 10) up, Tesla V100 included, but not on the CMP 170HX; **Proxima**, **NEB**, **Parallax** and **Tenrai** run from Pascal (GTX 10) up; Tenrai needs about 2.3 GB of free video memory. On **AMD** every coin runs except **BTX**; Conflux needs more than 8 GB there too; the RX 6500 XT / 6400 and integrated Radeon graphics are not supported. A card without a kernel for the chosen coin says so in one line and the other cards keep mining.*

---

## Resources

- **Website:** [forgeminer.org](https://forgeminer.org)
- **Releases & news:** [t.me/ForgeMiner](https://t.me/ForgeMiner)
- **Support & chat:** [t.me/ForgeMinerChat](https://t.me/ForgeMinerChat)
- **Discord:** [discord.gg/CyU6ASQWSy](https://discord.gg/CyU6ASQWSy)
- **CMP hardware unlock guide:** [wiki · CMP hardware unlock](https://github.com/0xHashRaptor/ForgeMiner/wiki/CMP-unlock)

---

<p align="center"><sub>© 2026 ForgeMiner. Not affiliated with NVIDIA or AMD. Mine responsibly.</sub></p>
