# Hermes setup

Hermes Desktop is the AI agent that runs the mentor bots. It's free — the
bots run on Qwen3 8B locally (Ollama), with Gemini's free tier as the
fallback.

## What it is

Hermes Desktop runs on my PC. I sign in with the Nous Portal login, so the
cloud models run on Nous's servers. The bots' brains (profiles, prompts,
settings) live in the Hermes data folder on the PC — by default
`%LOCALAPPDATA%\hermes`, or wherever `HERMES_HOME` points. Only the lesson
notes the bots write go into the vault; the brains stay in the Hermes folder,
so back them up separately.

## Install and sign in

1. Install Hermes Desktop.
2. Sign in with the Nous Portal login.

## Make a mentor bot

1. In Hermes Desktop, create a new Bot (Bot Mode is built in). Give it a
   name and a title.
2. Paste the shared rules and the role prompt as the bot's
   role/instructions. Mine are in [mentors/](../mentors/) — one file per bot.
3. Point the bot at your vault: put this line at the top of the bot's
   SOUL.md, with your own vault path:

   `My Obsidian vault is at <path>. Use the Obsidian skill to read it.`

   Then switch on the built-in Obsidian skill for the bot. (The `.env` /
   `OBSIDIAN_VAULT_PATH` route is the CLI way; on Hermes Desktop the
   SOUL.md line is what works. There is no env-var field in the Desktop
   UI.)
4. Set the bot's provider to Ollama — a local endpoint:

   - Endpoint: `http://localhost:11434` (Hermes appends `/v1` itself).
   - Model: `qwen3:8b-64k` — the 64K-context build (see below); stock
     Qwen3 8B only loads 40,960 tokens and Hermes needs 64,000+.

   Gemini 3 Flash is the fallback, if local can't do something — a custom
   endpoint:

   - Endpoint: `https://generativelanguage.googleapis.com/v1beta/openai/`
   - API Mode: Chat Completions
   - Paste your Google AI Studio API key into Hermes. Never paste it in
     chat or put it in a repo.
   - Model: `gemini-3-flash-preview` ("Gemini 3 Flash - Preview" in Hermes).

## Why Qwen3 8B, with Gemini as the fallback

The bots run on Qwen3 8B locally (Ollama) by default — no API limits,
and it reads the vault just like Gemini does (vault-read test passed
Dec 3, 2026). The smaller local models can't run the mentors — they
fumble Hermes's tool calls — so Qwen3 8B is the one. It needs a 64K
context Modelfile (`qwen3:8b-64k`); stock Qwen3 8B loads at 40,960
tokens and Hermes needs 64,000+. Gemini 3 Flash (free tier) is the
fallback — stronger, and proven on the full lesson flow including the
lesson-note write, which is still unproven on local. Local Ollama is
still great for plain chat and for anything that talks to Ollama
directly (Open WebUI, n8n, Project Casefile).

Notes still go to Obsidian — the files stay local in the vault. On the
Gemini fallback, the thinking runs on Google's servers, and free-tier
prompts may be used for training.

Free-tier notes: the fallback is Gemini 3 Flash (`gemini-3-flash-preview`), measured Dec 3, 2026 at 5 requests a minute, about 250K tokens a minute, and 20 requests a day — which is why the bots run local by default and keep Gemini as the fallback. `gemini-2.5-flash` was retired Dec 1, 2026; requests auto-route to `gemini-3.5-flash-lite`. Limits are per model per project, so splitting bots across models gives separate daily budgets. Check your real numbers at aistudio.google.com/rate-limit.

| Model | Free-tier limit | Role |
| --- | --- | --- |
| `gemini-3-flash-preview` | 5 RPM / ~250K TPM / 20 RPD (measured Dec 3, 2026) | The fallback |
| `gemini-3.8-flash` | Check at aistudio.google.com/rate-limit | Alternative — more power than 3 Flash |
| `gemini-3.5-flash-lite` | Check at aistudio.google.com/rate-limit | Alternative — lighter; good if the fallback gets used a lot |

The default Hermes profile (the one the Discord gateway talks to) runs
`gemini-3-flash-preview` — a different profile, a different model ID.
Don't copy one profile's model into the other.

## Local models in Hermes

Ollama's library lists 4,800+ models; Hermes runs one at a time, so the
library size is not the bottleneck — the hardware is. The 8B models run
on this PC; anything bigger would need a server with a serious GPU.

Hermes's built-in provider list includes local options such as LM
Studio and llama.cpp, and Ollama itself is the pick here. The mentor
bots use Ollama, and that's the setup these docs describe.

## Back up Hermes before you touch anything

Hermes updates have wiped profiles before (the 2026-07-12 incident).
Before an update: back up `%LOCALAPPDATA%\hermes` — profiles, prompts,
settings, memory, everything.

## Moving a bot to a new PC

The brain lives in the Hermes data folder (`%LOCALAPPDATA%\hermes` by
default, or wherever `HERMES_HOME` points), not in the vault. Copy that
folder across, install Hermes, and sign in the same way. The vault
follows through Obsidian Sync / Google Drive — the brain doesn't, so it
travels separately.
