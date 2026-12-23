# Hermes setup

Hermes Desktop is the AI agent that runs the mentor agents. It's free. The
agents run on Qwen3 8B locally (Ollama), with Gemini's free tier as the
fallback.

## What it is

Hermes Desktop runs on your computer. Sign in with your Hermes account, so
any cloud models run on the provider's servers. The agents' brains (profiles,
prompts, settings) live in the Hermes data folder on the computer, by default
`%LOCALAPPDATA%\hermes`, or wherever `HERMES_HOME` points. Only the lesson
notes the agents write go into the vault; the brains stay in the Hermes folder,
so back them up separately.

## Install and sign in

1. Install Hermes Desktop.
2. Sign in with your Hermes account.

## Make a mentor agent

1. In Hermes Desktop, create a new Bot (Bot Mode is built in). Give it a
   name and a title.
2. Paste the shared rules and the role prompt as the agent's
   role/instructions. Mine are in [mentors/](../mentors/): one file per agent.
3. Point the agent at your vault: put this line at the top of the agent's
   SOUL.md, with your own vault path:

   `My Obsidian vault is at <path>. Use the Obsidian skill to read it.`

   Then switch on the built-in Obsidian skill for the agent. (The `.env` /
   `OBSIDIAN_VAULT_PATH` route is the CLI way; on Hermes Desktop the
   SOUL.md line is what works. There is no env-var field in the Desktop
   UI.)
4. Set the agent's provider to Ollama, a local endpoint:

   - Endpoint: `http://localhost:11434` (Hermes appends `/v1` itself).
   - Model: `qwen3:8b-64k`, the 64K-context build (see below); stock
     Qwen3 8B only loads 40,960 tokens and Hermes needs 64,000+.

   Gemini 3 Flash is the fallback, if local can't do something: a custom
   endpoint:

   - Endpoint: `https://generativelanguage.googleapis.com/v1beta/openai/`
   - API Mode: Chat Completions
   - Paste your Google AI Studio API key into Hermes. Never paste it in
     chat or put it in a repo.
   - Model: `gemini-3-flash-preview` ("Gemini 3 Flash - Preview" in Hermes).

## Why Qwen3 8B, with Gemini as the fallback

The agents run on Qwen3 8B locally (Ollama) by default, no API limits,
and they read the vault just like a cloud model does. A model with reliable
tool calling is the requirement, and Qwen3 8B meets it. It needs a 64K
context Modelfile (`qwen3:8b-64k`); stock Qwen3 8B loads at 40,960
tokens and Hermes needs 64,000+. Gemini 3 Flash (free tier) is the
fallback for anything local can't do. Local Ollama is also great for plain
chat and for anything that talks to Ollama directly.

Notes still go to Obsidian. The files stay local in the vault. On the
Gemini fallback, the thinking runs on Google's servers, and free-tier
prompts may be used for training.

Free-tier notes: the fallback is Gemini 3 Flash (`gemini-3-flash-preview`), about 5 requests a minute, about 250K tokens a minute, and 20 requests a day, which is why the agents run local by default and keep Gemini as the fallback. Limits are per model per project, so splitting agents across models gives separate daily budgets. Check your real numbers at aistudio.google.com/rate-limit.

| Model | Free-tier limit | Role |
| --- | --- | --- |
| `gemini-3-flash-preview` | 5 RPM / ~250K TPM / 20 RPD (check current limits) | The fallback |
| `gemini-3.8-flash` | Check at aistudio.google.com/rate-limit | Alternative: more power than 3 Flash |
| `gemini-3.5-flash-lite` | Check at aistudio.google.com/rate-limit | Alternative: lighter; good if the fallback gets used a lot |

The default Hermes profile (the one an optional chat gateway talks to) runs
`gemini-3-flash-preview`: a different profile, a different model ID.
Don't copy one profile's model into the other.

## Local models in Hermes

The agents run on Qwen3 8B locally by default. Hermes enforces a
64,000-token minimum context for reliable tool use, so the model needs
the 64K build:

- Endpoint: `http://localhost:11434` (Hermes appends `/v1` itself).
- The model name must be exact, and the model needs at least 64K
  context. That can mean building a custom Modelfile, because the
  `OLLAMA_CONTEXT_LENGTH` env var doesn't override model defaults.
- Qwen3 8B: build the 64K variant with
  `ollama show qwen3:8b --modelfile > Modelfile.qwen3`, set
  `PARAMETER num_ctx 65536` in it, then
  `ollama create qwen3:8b-64k -f Modelfile.qwen3`. Point the agent at
  `qwen3:8b-64k`.
- Ollama has NO auth. Never expose port 11434 remotely.

## Back up the brains

Run:

hermes backup

That makes a zip of the Hermes data folder. It contains credentials (API
keys, gateway tokens), so **never upload it to the cloud unencrypted**:
encrypt it first with 7-Zip AES-256 and a strong password, then upload.

