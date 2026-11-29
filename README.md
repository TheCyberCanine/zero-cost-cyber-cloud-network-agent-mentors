# Zero Cost Cyber Agent Mentor

I couldn't afford another subscription, so I built my own study system for $0.

I'm learning cybersecurity and I needed
something that works on my phone and my PC, remembers what I've studied, and
actually teaches me instead of just storing files.

So I built it out of free tools: an Obsidian vault, Google Drive, an AI agent
that lives on my PC, and three mentor bots that teach from my own notes.

This repo documents **how the stack was built**. It does not contain my notes —
no career profile, goals, or personal information. Just the build.

## How it fits together

One folder is the center of everything: the vault folder in Google Drive.
Every device and tool reads and writes that same folder.

```mermaid
flowchart TD
    Drive[Google Drive - vault folder]

    subgraph PCBox[My PC]
        PC[Drive for Desktop - Mirror files]
        ObsidianPC[Obsidian]
        Hermes[Hermes - mentor bots + Discord gateway]
    end

    subgraph PhoneBox[My phone]
        GSync[GSync]
        ObsidianPhone[Obsidian]
    end

    Muse[Muse - my AI assistant]
    Notebook[Gemini Notebook - reads study notes]
    Discord[Discord - Hermes_Bot]

    Drive <--> PC
    PC <--> ObsidianPC
    PC <--> Hermes
    Drive <--> GSync
    GSync <--> ObsidianPhone
    Drive <--> Muse
    Drive --> Notebook
    Hermes <--> Discord
```

A change anywhere ends up everywhere.

I edit a note on my phone, it syncs to Drive, then down to my PC, and the
next time a mentor bot opens the vault, it's there. A bot writes a lesson note
on my PC, it uploads to Drive, and it shows up on my phone.

## The pieces

| Piece | What it does | Cost |
|---|---|---|
| Obsidian + Google Drive | The vault — one folder of Markdown notes; Drive is the source of truth | Free |
| GSync | Syncs the Drive folder into Obsidian on iPhone. Needs your own Google Cloud OAuth client | Free |
| Drive for Desktop | Mirrors the same folder to the PC, so desktop apps read the files straight off the disk | Free |
| Hermes mentor bots | Three bots in Hermes Desktop (Bot Mode): Networking, Azure, and Cyber Mentors. Each reads the vault, writes lesson notes back, and runs on Gemini 3 Flash (free tier) — $0 in API credits. Setup: [docs/hermes-setup.md](docs/hermes-setup.md) | Free |
| Discord gateway | Talk to Hermes from Discord — DMs and @mentions in server channels. PC must be on; the gateway talks to the default profile, not the mentors | Free |
| Gemini Notebook | Study notes as sources for audio overviews, study guides, and quizzing. It reads from the vault, never writes back | Free |
| Bases dashboard | An Obsidian Bases dashboard: cert-path table, kanban board of certs by status, and a table of all vault notes — the file is [obsidian/Dashboard.base](obsidian/Dashboard.base), copy it into your vault root | Free |

## The rules that keep it working

- **One folder, one truth.** Everything reads and writes the same vault folder. A second copy anywhere means two versions drifting apart.
- **One sync method per device.** PC is Drive for Desktop only, phone is GSync only. Never run both on the same device against the same folder.
- **Google Docs copies are for reading only.** Edits there don't flow back into the vault.
- **The bots' brains live outside the vault**, in the Hermes data folder. Only the lesson notes they write go into the vault — so back the brains up separately with `hermes backup`.

## How I built it

1. Created the vault folder in Google Drive and seeded it with starter notes.
2. Set up a Google Cloud project for GSync: enabled the Drive API, created an OAuth consent screen, created a Web application OAuth client with GSync's redirect URI, and added myself as a test user. Publish the app under Audience, or Google logs you out every 7 days. Full walkthrough: [docs/gsync-setup.md](docs/gsync-setup.md).
3. Installed GSync on iPhone, signed in with the OAuth client, set the Drive folder, first sync.
4. Opened the vault on PC via Drive for Desktop — Mirror files, not Stream, because local apps need the real files on disk.
5. Set up Hermes Desktop and designed the mentor bots — full Hermes walkthrough: [docs/hermes-setup.md](docs/hermes-setup.md). Wrote their role prompts — [Networking Mentor](mentors/networking-mentor.md), [Azure Mentor](mentors/azure-mentor.md), and [Cyber Mentor](mentors/cyber-mentor.md). Each bot reads the vault first, teaches one step at a time, and writes a lesson note back after each session.
6. Built the Bases dashboard (cert path table, cert board, vault notes) — the file is [obsidian/Dashboard.base](obsidian/Dashboard.base).
7. Created a Gemini Notebook, reserved for study notes.
8. Set up the Discord gateway so I can talk to Hermes from my phone: created a Discord application and bot, ran `hermes gateway setup`, started the gateway. Full walkthrough: [docs/discord-gateway.md](docs/discord-gateway.md).

## What I learned

- Local models chat fine, but they fumble Hermes's tool calls — Gemma 3 4B doesn't support tools at all, and Qwen3 4B and Qwen2.5 7B mangled the tool-call format — so the mentor bots run on Gemini 3 Flash (free tier) instead. Local Ollama is still great for plain chat and anything that talks to Ollama directly.
- Small models can teach the basics fine, but they invent details on exact syntax — KQL, Mermaid, subnet math. Verify anything exact against the official source, even from a frontier model.
- A 4B model fits a 10GB GPU easily at 64K context. A 7–8B model hits the KV cache wall at that size, so it needs a smaller context or a quantized cache.
- The cloud is the backup, not the thing apps read from. Apps read the local folder; sync just keeps that folder the same everywhere.
- The Discord gateway only picks up a new token after a restart — the old process keeps running with the old config. And the model name has to be the exact lowercase API ID (`gemini-3-flash-preview`, not `Gemini-2.5-flash`) or Google rejects the request.

## What's next

- More mentor bots for other subjects — same recipe, new role prompt, new subject folder.
- Certs, in order: Network+ → SC-200 → SC-300 → AZ-104 → SC-500, then CySA+, Linux+, and SecAI+ (CompTIA Security AI).
- IAM: Entra ID deep dive — Conditional Access, dynamic Conditional Access, PIM, identity governance, access reviews, dynamic permissions, passwordless and phishing-resistant MFA.
- Microsoft stack: Sentinel (in the Defender portal via ISOC), Defender XDR and Defender for Endpoint, Defender for Cloud, Intune, Azure Policy, Microsoft Purview, Azure AI Foundry and Azure OpenAI, Microsoft 365 Copilot and Copilot Studio, Microsoft Graph Security API.
- Fortinet: FortiGate firewalls and the NSE cert track.
- Skills underneath: KQL, Sentinel playbooks and SOAR, Wireshark and Nmap, Nessus for vulnerability management, Python for automation, Git and GitHub, Docker and containers, n8n workflow automation, Terraform and Bicep, Azure Arc, Checkov and tfsec, Zero Trust principles.
- GRC layer: NIST CSF 2.0, NIST RMF, SP 800-53, ISO 27001, CIS Benchmarks, DISA STIGs, MITRE ATT&CK (including ICS), NERC CIP.
- AI security layer: OWASP Top 10 for LLMs, NIST AI RMF, EU AI Act, prompt-injection defense, AI agent supervision, securing AI workloads (Entra Agent ID, Agent 365, Copilot agents, Foundry guardrails, Defender for AI), Microsoft Perception (agentic SOC — red, blue, and green team agents).
- Projects: hands-on Sentinel and Defender labs, and [Project Casefile](docs/project-casefile.md) — the Wazuh → n8n → Ollama triage → DFIR-IRIS SOAR pipeline, with RAG on top later.

## Cost

$0. Every piece is a free tier, a free plugin, or a local model running on hardware I already own.
