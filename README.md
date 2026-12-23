# Zero Cost Cyber Cloud Network Agent Mentors

I built my own study system for $0.

I'm learning cybersecurity and I needed
something that works on my phone and my PC, remembers what I've studied, and
actually teaches me instead of just storing files.

So I built it out of free tools: an Obsidian vault, Google Drive, an AI agent
that lives on my PC, and three mentor agents that teach from my own notes.

This repo documents **how the stack was built**, with the mentor prompts written as reusable templates. Fill in the placeholders with your own notes, folders, and study topics. It does not contain anyone's actual notes.

**The mentors:** [Networking](mentors/networking-mentor.md) · [Azure](mentors/azure-mentor.md) · [Cyber](mentors/cyber-mentor.md)

**Setup guides:** [Hermes](docs/hermes-setup.md) · [GSync](docs/gsync-setup.md) · [Dashboard](obsidian/Dashboard.base)

## Microsoft Learn MCP

The Azure mentor is connected to Microsoft's official Learn MCP server (https://learn.microsoft.com/api/mcp) over Streamable HTTP. It has three read-only tools: microsoft_docs_search, microsoft_docs_fetch, and microsoft_code_sample_search. The model runs locally (qwen3:8b via Ollama); only docs search queries leave the machine. Tested on Conditional Access policy evaluation and Entra Privileged Identity Management, with citations to the Microsoft Learn pages used.

## How it fits together

One folder is the center of everything: the vault folder in Google Drive.
Every device and tool reads and writes that same folder.

![How the stack fits together](diagrams/stack-pipeline.gif)

A change anywhere ends up everywhere.

I edit a note on my phone, it syncs to Drive, then down to my PC, and the
next time a mentor agent opens the vault, it's there. An agent writes a lesson note
on my PC, it uploads to Drive, and it shows up on my phone.

## The pieces

| Piece | What it does | Cost |
|---|---|---|
| Obsidian + Google Drive | The vault: one folder of Markdown notes; Drive is the source of truth | Free |
| GSync | Syncs the Drive folder into Obsidian on iPhone. Needs your own Google Cloud OAuth client | Free |
| Drive for Desktop | Mirrors the same folder to the PC, so desktop apps read the files straight off the disk | Free |
| Hermes mentor agents | Three agents in Hermes Desktop (Bot Mode): Networking, Azure, and Cyber Mentors. Each reads the vault, writes lesson notes back, and runs on Qwen3 8B locally (Ollama) for $0 with no API limits, with Gemini 3 Flash (free tier) as the fallback. Setup: [docs/hermes-setup.md](docs/hermes-setup.md) | Free |
| Chat gateway (optional) | Talk to Hermes from a chat app, for example Discord: DMs and @mentions in server channels. The host computer must be on; the gateway talks to the default profile, not the mentors | Free |
| Gemini Notebook | Study notes as sources for audio overviews, study guides, and quizzing. It reads from the vault, never writes back | Free |
| Bases dashboard | An Obsidian Bases dashboard: cert-path table, kanban board of certs by status, and a table of all vault notes. The file is [obsidian/Dashboard.base](obsidian/Dashboard.base), copy it into your vault root | Free |

## The rules that keep it working

- **One folder, one truth.** Everything reads and writes the same vault folder. A second copy anywhere means two versions drifting apart.
- **One sync method per device.** PC is Drive for Desktop only, phone is GSync only. Never run both on the same device against the same folder.
- **Google Docs copies are for reading only.** Edits there don't flow back into the vault.
- **The agents' brains live outside the vault**, in the Hermes data folder. Only the lesson notes they write go into the vault, so back the brains up separately with `hermes backup`.

## How I built it

1. Created the vault folder in Google Drive and seeded it with starter notes.
2. Set up a Google Cloud project for GSync: enabled the Drive API, created an OAuth consent screen, created a Web application OAuth client with GSync's redirect URI, and added myself as a test user. Publish the app under Audience, or Google logs you out every 7 days. Full walkthrough: [docs/gsync-setup.md](docs/gsync-setup.md).
3. Installed GSync on iPhone, signed in with the OAuth client, set the Drive folder, first sync.
4. Opened the vault on PC via Drive for Desktop. Mirror files, not Stream, because local apps need the real files on disk.
5. Set up Hermes Desktop and designed the mentor agents. Full Hermes walkthrough: [docs/hermes-setup.md](docs/hermes-setup.md). Wrote their role prompts: [Networking Mentor](mentors/networking-mentor.md), [Azure Mentor](mentors/azure-mentor.md), and [Cyber Mentor](mentors/cyber-mentor.md). Each agent reads the vault first, teaches one step at a time, and writes a lesson note back after each session.
6. Built the Bases dashboard (cert path table, cert board, vault notes). The file is [obsidian/Dashboard.base](obsidian/Dashboard.base).
7. Created a Gemini Notebook, reserved for study notes.
8. Optional: set up a chat gateway so Hermes is reachable from another device. Discord example: create a Discord application and bot, run `hermes gateway setup`, start the gateway. Full walkthrough: [docs/discord-gateway.md](docs/discord-gateway.md).

## What I learned

- The mentor agents run on Qwen3 8B (`qwen3:8b-64k`) locally by default, with no API limits, and they read the vault just like Gemini does. Gemini 3 Flash (free tier) is the fallback. Local Ollama is still great for plain chat and anything that talks to Ollama directly.
- Small models can teach the basics fine, but they invent details on exact syntax: KQL, Mermaid, subnet math. Verify anything exact against the official source, even from a frontier model.
- Model sizing matters at 64K context: a 7-8B model needs enough GPU memory for the model plus KV cache, or part of it spills into system RAM and replies slow down as the chat grows. Pick a model size your hardware can hold at the context length you need.
- The cloud is the backup, not the thing apps read from. Apps read the local folder; sync just keeps that folder the same everywhere.
- A chat gateway only picks up a new token after a restart. The old process keeps running with the old config. And the model name has to be the exact lowercase API ID (`gemini-3-flash-preview`) or Google rejects the request.

## Cost

$0. Every piece is a free tier, a free plugin, or a local model running on hardware I already own.
