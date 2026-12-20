# Hi, I'm Isaac Spence 👋

**IT and systems enthusiast** who builds real, running infrastructure: Linux servers, Docker stacks, private networking, Python automation, and local AI on edge hardware. Currently working toward **CompTIA A+**.

My main lab is a headless **Raspberry Pi 5** that runs a private cloud, a smart-home hub, network-wide ad blocking, monitoring, and my own local AI agent, all reachable securely from my phone over Tailscale and able to recover on its own after a power outage.

## Focus areas

- **Linux and systems administration:** Debian, systemd services, storage and `fstab`, boot resilience, performance tuning
- **Docker and self-hosted infrastructure:** Docker Compose stacks, 15+ services on one board
- **Tailscale networking and HTTPS:** mesh VPN, Tailscale Serve certificates, MagicDNS, zero open inbound ports, DNS filtering with AdGuard Home
- **Python automation:** standard-library daemons and APIs, SQLite, systemd integration
- **Local AI on edge hardware:** Ollama on a Raspberry Pi 5 with benchmark-driven tuning
- **Certification:** CompTIA A+ (in progress)

## Featured projects

| Project | What it is | Stack |
| --- | --- | --- |
| [**gabriel-pi-agent**](https://github.com/ispence2/gabriel-pi-agent) | Private local AI agent whose "body" is the Pi: live vitals, Docker control, file browser, memory, and an iPhone-first PWA | Python stdlib, Ollama, SQLite, PWA, Tailscale |
| [**maid-bot**](https://github.com/ispence2/maid-bot) | Always-on file auto-sorter: extension rules + local LLM classification + keyword fallback, never overwrites | Python stdlib, Ollama, systemd |
| [**blackpi2-homelab**](https://github.com/ispence2/blackpi2-homelab) | Power-loss-resilient Pi 5 homelab: private cloud, media, smart home, DNS, and monitoring over Tailscale HTTPS | Docker Compose, systemd, Tailscale, Debian |
| [**GrAcIeFlutter**](https://github.com/ispence2/GrAcIeFlutter) | Cross-platform app project | Flutter, Dart |

## Results I'm proud of

- Ran **15 containers plus a local LLM** on a single 8 GB Raspberry Pi 5.
- Found that **3 inference threads beat 4** on a busy Pi (3.2-3.6 tok/s vs 2.7 tok/s) and tuned Ollama (`q8_0` KV cache, flash attention, model always resident).
- Built an AI agent in **zero-dependency Python** that uses about **33 MB of RAM**.
- Designed for **cold-boot recovery**: `nofail` USB mounts, ordered systemd startup, and auto-restarting containers.

## Hardware and stack

| Layer | What I use |
| --- | --- |
| Hardware | Raspberry Pi 5 (8 GB), 256 GB microSD, 512 GB USB storage, active cooling |
| OS | Raspberry Pi OS 64-bit (Debian 13 "trixie"), headless |
| Services | Docker + Compose, systemd, Dockge |
| Networking | Tailscale (MagicDNS, Serve HTTPS, Taildrop), AdGuard Home |
| AI | Ollama (`llama3.2:3b`), Open WebUI |
| Languages | Python, JavaScript, Bash, YAML |

![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Debian](https://img.shields.io/badge/Debian-A81D33?logo=debian&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-C51A4A?logo=raspberrypi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?logo=tailscale&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000)
