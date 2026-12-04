# Hermes setup

Hermes Desktop is the AI agent that runs the mentor bots. It's free — the
bots run on Gemini's free tier, and anything local runs on Ollama.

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
   role/instructions. Mine are in [mentors/](mentors/) — one file per bot.
3. Point the bot at your vault: put this line at the top of the bot's
   SOUL.md, with your own vault path:

   `My Obsidian vault is at <path>. Use the Obsidian skill to read it.`

   Then switch on the built-in Obsidian skill for the bot. (The `.env` /
   `OBSIDIAN_VAULT_PATH` route is the CLI way; on Hermes Desktop the
   SOUL.md line is what works. There is no env-var field in the Desktop
   UI.)
4. Set the bot's provider to "Gemini Flash" — a custom endpoint:

   - Endpoint: `https://generativelanguage.googleapis.com/v1beta/openai/`
   - API Mode: Chat Completions
   - Paste your Google AI Studio API key into Hermes. Never paste it in
     chat or put it in a repo.
   - Model: `gemini-3.0-flash` ("Gemini 3 Flash - Preview" in Hermes).

## Why Gemini, not a local model

Local models chat fine, but most fumble Hermes's tool calls — and the
mentors depend on tool calls to read the vault and write lesson notes
back. Gemma 3 4B doesn't support tools at all. Qwen3 4B and Qwen2.5 7B
both mangled the tool-call format. One exception, tested Dec 3, 2026:
Qwen3 8B passed a vault-read test — it read a vault note and reported
its contents exactly. So the bots run on Gemini 3 Flash (free tier) by
default, and Qwen3 8B is the limit-free fallback when the free-tier cap
is hit. It needs a 64K context Modelfile (`qwen3:8b-64k`) — stock Qwen3
8B loads at 40,960 tokens and Hermes needs 64,000+. The lesson-note
write on local is still unproven. Local Ollama is still great for plain
chat and for anything that talks to Ollama directly (Open WebUI, n8n,
Project Casefile).

Notes still go to Obsidian — the files stay local in the vault. Only the
thinking runs on Google's servers, and free-tier prompts may be used for
training.

Free-tier notes: `gemini-2.5-flash` is retired for new API users (Google
returns HTTP 404). `gemini-3.8-flash` is the best free power at about 20
requests a day; `gemini-3.5-flash-lite` is weaker but allows about 500 a
day. Limits are per model per project, so splitting bots across models
gives separate daily budgets. Check your real numbers at
aistudio.google.com/rate-limit. If a cap is hit, flip the bot to Qwen3
8B (`qwen3:8b-64k`) — it can read the vault, so it can keep teaching,
not just plain chat.

The default Hermes profile (the one the Discord gateway talks to) runs
`gemini-3-flash-preview` — a different profile, a different model ID.
Don't copy one profile's model into the other.

## Local models in Hermes (optional)

Hermes enforces a 64,000-token minimum context for reliable tool use. If
you point a bot at Ollama anyway:

- Endpoint: `http://localhost:11434` (Hermes appends `/v1` itself).
- The model name must be exact, and the model needs at least 64K
  context — for Qwen2.5 7B that meant building a custom `qwen2.5:7b-64k`
  Modelfile, because the `OLLAMA_CONTEXT_LENGTH` env var doesn't override
  model defaults.
- Qwen3 8B (tested Dec 3, 2026): build the 64K variant with
  `ollama show qwen3:8b --modelfile > Modelfile.qwen3`, set
  `PARAMETER num_ctx 65536` in it, then
  `ollama create qwen3:8b-64k -f Modelfile.qwen3`. Point the bot at
  `qwen3:8b-64k`.
- Ollama has NO auth — never expose port 11434 via Cloudflare Tunnel or
  Tailscale serve.

## Back up the brains

Run:

hermes backup

That makes a zip of the Hermes data folder. It contains credentials (API
keys, the Discord token), so **never upload it to the cloud unencrypted**
— encrypt it first with 7-Zip AES-256 and a strong password, then upload.

## Moving Hermes off the C: drive

The order that keeps it safe:

1. Pin the external drive's letter first (Disk Management → Change Drive
   Letter). Windows hands USB drives whatever letter is free, so the
   letter can change and break Hermes's paths.
2. Run `hermes backup` (and encrypt it, above).
3. Move `HERMES_HOME` to the external drive.
