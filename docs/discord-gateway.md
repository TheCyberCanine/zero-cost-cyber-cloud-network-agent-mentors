# Optional chat gateway (Discord example)

Talk to Hermes from a chat app instead of only from Hermes Desktop on the
host computer. This walkthrough uses Discord as the example; adapt it to
whatever gateway you prefer.

Name the bot whatever you like. It talks to the **default Hermes profile**, not the
mentor agents. The mentors are separate profiles in Hermes Desktop. DMs work,
and so do server channels when you @mention the bot.

The host computer has to stay on. The gateway runs on it, and closing the
terminal stops the gateway.

## Setup

1. Discord Developer Portal → New Application. Name it `Hermes`.
2. Bot page → turn on **Message Content Intent** and **Server Members
   Intent** → Save Changes.
3. Bot page → **Reset Token** → copy the token. Never paste it in chat or
   put it in the repo. It goes straight into the gateway setup.
4. Optional: change the bot username on the Bot page (lowercase, 2–32
   characters, letters, numbers, underscores, periods).
5. On the host computer, run:

   hermes gateway setup

   Pick Discord, paste the token when asked. When it asks who to allow,
   allow yourself: your Discord user ID (Settings → Advanced → Developer
   Mode on, then right-click your name → Copy User ID). Leave the home
   channel empty; set it later with `/sethome` in a Discord channel once
   the bot is running.
6. Start the gateway and leave the terminal open:

   hermes gateway start

7. Add the bot to a server with the invite link the setup prints, then DM
   it or @mention it in a channel.

## Commands in the chat app

- `/new`: start a clean session (also the fix for a stale or broken
  session).
- `/model`: switch models.
- `/sethome`: make the current chat the home channel. Cron job results
  and cross-platform messages get delivered there.

## Gotchas I hit

- **Restart the gateway after setup.** If a gateway process was already
  running before the setup finished, it keeps the old config and never
  connects to the new bot. `hermes gateway stop`, then
  `hermes gateway start`.
- **The model name has to be the exact lowercase API ID.** The default
  profile had `Gemini-2.5-flash` and Google rejected every request with
  HTTP 400, "unexpected model name format". `gemini-3-flash-preview`
  works. The mentors run `qwen3:8b-64k` locally; Gemini 3 Flash
  (`gemini-3-flash-preview`) is their fallback. The default profile runs
  `gemini-3-flash-preview`: a different profile, a different model ID,
  so don't copy one into the other.
- **Gateway chats don't show in Hermes Desktop.** Sessions are separate
  per surface. A Discord conversation lives in Discord, a Desktop
  conversation lives in Desktop. The profile's memory is shared, but the
  threads aren't. Don't run the same conversation in both places at once.
- **Free-tier caps are per model, per project.** Local models do not touch a cloud budget at all. Only a cloud fallback draws from its daily cap; check the real numbers at aistudio.google.com/rate-limit.
