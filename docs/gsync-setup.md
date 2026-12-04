# Syncing an Obsidian vault to Google Drive with GSync

GSync is a free community Obsidian plugin that syncs a vault with a Google
Drive folder, two ways. I use it to edit my vault from my iPhone. It needs
your own Google Cloud OAuth client — that's the fiddly part, and this guide
covers it end to end.

Plugin page: https://community.obsidian.md/plugins/gsync

## What you need

- A Google account
- Obsidian on your iPhone (or Android)
- A folder in Google Drive holding your vault

## Part 1: Make a Google Cloud OAuth client

1. Go to the [Google Cloud Console](https://console.cloud.google.com/) and
   create a project.
2. Enable the **Google Drive API** for the project (APIs & Services →
   Library → search "Google Drive API" → Enable).
3. Go to **Auth Platform → Audience** (the OAuth consent screen). Choose
   **External**, and add your own Google account as a **test user**.
4. Fill in the **Branding** page: app name, user support email, developer
   contact email. This only ever shows on your own sign-in screen — nothing
   here is public.
5. Go to **Clients** (Credentials) → **Create credentials → OAuth client
   ID**. Choose **Web application**.
6. Under **Authorized redirect URIs**, add exactly:

   `https://dg0988.github.io/ObsidianGSync/callback.html`

7. Copy the **Client ID** and **Client secret** it gives you. The secret is
   like a password — never share it, never commit it to a repo, never paste
   it into a chat.
8. **Publish the app** under Audience. If you don't, Google logs you out
   every 7 days (Testing mode). If the Publish button is greyed out, go back
   and complete/save the Branding page first.

## Part 2: Install GSync

In Obsidian on your phone: Settings → Community plugins → Browse → search
"GSync" → Install → Enable.

## Part 3: Sign in

1. Go to Settings → GSync.
2. Paste in your Client ID and Client secret.
3. Tap **Sign in with Google** and approve.

Google may show an "Advanced → Go to (app name) (unsafe)" warning because the app is unverified — that's expected, not an error. Tap Advanced, then Go to keep signing in. You do not need to submit the app for verification.

If you get **"Access blocked: dg0988.github.io has not completed the Google
verification process... Error 403: access_denied"**, your account isn't on
the test-user list yet. Add it under Auth Platform → Audience (step 3
above) and try again.

The consent screen asks for full Drive access ("See, edit, create, and
delete all of your Google Drive files"). That's Google's all-or-nothing
Drive permission — GSync only touches the folder you point it at. The
callback page (`dg0988.github.io`) is a static page with no server code that
stores nothing; it just hands the one-time code back to Obsidian. You can
revoke access anytime in your Google Account settings.

## Part 4: Point it at your vault

Set the **Google Drive folder** field to your vault folder's name, exactly
as it appears in Drive (for example, `Muse Vault`). Don't use the "More
folders" folder-pair field for your main vault — that's for syncing extra
folders.

Then tap **Sync now**. On the first sync, keep Obsidian open with the screen
on until it finishes.

## Rules that keep it working

- **One sync method per device.** If a device's vault lives inside Drive for
  Desktop, don't also run GSync on that device against the same folder. My
  setup: PC uses Drive for Desktop, phone uses GSync.
- **Conflicts are safe.** If the same note changes in two places, GSync
  keeps the local version and saves the Drive version as
  `note (conflict YYYY-MM-DD HHmm).md`. Nothing is lost; you pick the winner.
- **Deletes go to trash**, not permanent delete.
- **Alternative sign-in:** you can copy a refresh token from a device
  that's already signed in and paste it into "Refresh token (manual)" on
  another device, instead of signing in again.
