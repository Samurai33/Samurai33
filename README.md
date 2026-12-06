<div align="center">

<img src="assets/samurai33_banner_github.png" alt="Samurai — cybersecurity, AI systems and full-stack engineering" width="100%">

**I build, secure and run software on my own infrastructure — and keep it online.**

[n3xus.dev](https://n3xus.dev) · [status](https://status.n3xus.dev) · [LinkedIn](https://www.linkedin.com/in/th1rangel) · [contato@n3xus.dev](mailto:contato@n3xus.dev)

</div>

I'm Thiago "Samurai" Rangel, founder of [N3XUS](https://github.com/N3xusD3v) in São Paulo. I ship web apps, AI tools and security work end to end — code, servers, monitoring and the 3 a.m. alert. Security-first, evidence-driven, and production is a gate, not a vibe.

## Now

<sub>Updated December 2026</sub>

- **Together** — a 3D virtual office with spatial voice; the native iPhone app is next.
- **Diário de Bordo** — digital pilot logbook; the Android app is on its way to Google Play.
- **cAIm** — AI intelligence console that writes analyst-style briefs from live GDELT and CISA data.

## Live in production

| Project | What it does |
|---|---|
| **[CyberJust](https://cyberjus.org)** · [repo](https://github.com/Samurai33/CyberJust) | Podcast and site on real Brazilian cybercrime cases, AI-voiced, on 6 platforms<br><sub>Next.js · Python · Whisper</sub> |
| **[Diário de Bordo](https://db.n3xus.dev)** | Pilot logbook with digital signature (ANAC Res. 458/2017), multi-tenant, LGPD by design<br><sub>Next.js · Fastify · Supabase</sub> |
| **[Together](https://together.n3xus.dev)** | 3D office for remote teams: walk up to someone and talk<br><sub>Three.js · LiveKit · Supabase</sub> |
| **[Ops Log AI](https://opslog.n3xus.dev)** | Flight logs, fuel receipts and maintenance photos → human-reviewed records<br><sub>TypeScript · Firebase · LLMs</sub> |
| **[status.n3xus.dev](https://status.n3xus.dev)** | Public status of every service, database, link and the power supply<br><sub>Prometheus · Cloudflare Workers</sub> |

## How it runs

- **Compute:** Proxmox on a Dell R730 plus a self-built X99 node; apps deployed with Coolify and Docker.
- **Edge:** Cloudflare Tunnel, Access and Workers in front of everything — no open ports.
- **Watch:** 100+ health checks and 120+ alert rules feeding Telegram, 24/7 ([sanitized version is open source](https://github.com/Samurai33/n3xus-lab-observability)).
- **Power:** UPS on NUT plus a diesel generator, so "online" survives a blackout.

<details>
<summary><b>Architecture</b></summary>

```mermaid
flowchart LR
  U([Users]) --> CF[Cloudflare<br/>Tunnel · Access · Workers]
  CF --> PX[Proxmox<br/>Dell R730 + X99]
  PX --> CO[Coolify apps<br/>Docker]
  PX --> DB[(Postgres · Supabase)]
  PM[Prometheus] -. scrapes .-> PX
  PM --> AM[Alertmanager] --> TG([Telegram])
  UPS[UPS + generator] -. NUT .-> PM
  PX -. nightly backup .-> R2[(Cloudflare R2)]
```

</details>

## Open source

- **[n3xus-lab-observability](https://github.com/Samurai33/n3xus-lab-observability)** — this lab's monitoring stack, sanitized: Proxmox, MikroTik, UPS and backup checks, Docker Compose quickstart.
- **[CyberJust](https://github.com/Samurai33/CyberJust)** — unit and E2E tests, `SECURITY.md`, 200+ issues and PRs with conventional commits.
- **[n3xus-video-factory](https://github.com/Samurai33/n3xus-video-factory)** — self-hosted agentic video pipeline with human review gates.

<details>
<summary><b>Recently pushed</b> · refreshed daily</summary>
<br>

<!-- SHIPPING:START -->
| Repository | What it is | Stack | Last push |
|---|---|---|---|
| [MarolaOT-Scripts](https://github.com/Samurai33/MarolaOT-Scripts) | Reproducible automation, diagnostics and safe maintenance for MarolaOT / OTClient / vBot 4.8 — backup, rollback, PowerShell CI. | Python | today |
| [VoltEra-Nexus-The-Energy-Consciousness-Protocol](https://github.com/Samurai33/VoltEra-Nexus-The-Energy-Consciousness-Protocol) | Interactive digital-art experience connecting clean energy, decentralized infrastructure and speculative technology. | TypeScript | today |
| [GreenPulse](https://github.com/Samurai33/GreenPulse) | Sustainable datacenter monitoring for energy, carbon impact, SRE health and idle-resource optimization. | TypeScript | today |
| [CyberJust](https://github.com/Samurai33/CyberJust) | Cybersecurity media and education experience exploring Brazilian cybercrime cases, specialists and digital protection. | Python | today |
| [n3xus-lab-observability](https://github.com/Samurai33/n3xus-lab-observability) | Prometheus + Alertmanager monitoring for a self-hosted Proxmox lab: UPS (NUT), IPMI, vzdump backups, Docker, MikroTik (MKTXP), ICMP uplink probes and Proxmox→Telegram notifications. | Python | 1mo ago |
<!-- SHIPPING:END -->

</details>

<details>
<summary><b>Toolbox</b></summary>
<br>

| Layer | Tools |
|---|---|
| Infra | Proxmox VE, Linux, Docker, Coolify, Cloudflare, MikroTik |
| Observability | Prometheus, Alertmanager, NUT, Telegram |
| Frontend | TypeScript, React, Next.js, Astro, Three.js, Tailwind |
| Backend | Node.js, Python, Fastify, FastAPI, Supabase, PostgreSQL |
| AI | LLM agents, structured extraction, Whisper, voice pipelines |
| Security | Threat modeling, OWASP ASVS, CVSS, recon, LGPD |

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="metrics/contributions-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="metrics/contributions.svg">
  <img src="metrics/contributions.svg" alt="Contribution graph, regenerated daily by this repo's workflow">
</picture>

Off-screen I'm a helicopter flight instructor and a DJ: checklists and calm under pressure from one, timing and reading the room from the other.

> [!TIP]
> Need something built, secured or kept online? Write to [contato@n3xus.dev](mailto:contato@n3xus.dev).
