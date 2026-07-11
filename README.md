# Job & RFP Tracker

A password-gated dashboard of NY/NJ higher-ed roles, curriculum/AI RFPs, and corporate
training & AI change-management jobs, ranked by fit to Michelle's background. Hosted
free on GitHub Pages. Refreshing is manual and free — see "How to refresh" below.

## 1. Create the repo and push

From this folder:

```bash
git init
git add .
git commit -m "Initial commit: job & RFP tracker"
git branch -M main
```

Then on GitHub: create a new repository (public is simplest for free GitHub Pages — see
the note under step 4 if you'd rather keep it private). Don't initialize it with a
README/license on GitHub's side, then run:

```bash
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

## 2. Turn on GitHub Pages

In the repo on GitHub: **Settings → Pages → Source → Deploy from a branch → main →
/(root)**. Save. GitHub will give you a URL like
`https://YOUR_GITHUB_USERNAME.github.io/YOUR_REPO_NAME/` — that's the link you'll open
from any device.

## 3. Change the password

The default password is `jobsearch2026` — **change this**. In `index.html`, replace the
`PW_HASH` constant with the SHA-256 hash of your new password. To generate one, run in
a terminal:

```bash
node -e "console.log(require('crypto').createHash('sha256').update('yourNewPassword').digest('hex'))"
```

(No Node installed? Any "SHA-256 hash generator" search will give you a tool that does
the same thing — just don't use an untrusted site for anything more sensitive than this.)

Paste the resulting hash into `PW_HASH`, commit, and push.

**Important honesty note:** this is a client-side password gate. It stops casual
visitors and keeps the page out of search results (there's a `noindex` tag), but anyone
who views the page source can find the hash and, with effort, could brute-force a weak
password offline. It is not real security — don't put anything more sensitive than a
personal job search on this page. If you want real access control, look into making the
repo private with GitHub Pages' private-repo support (requires GitHub Pro) or a proper
OAuth-based gate.

## 4. How to refresh

There's no automated pipeline here, by design — it keeps this free. Instead, refreshing
happens in two steps whenever you want an update:

1. **In Cowork, ask Claude to refresh your job tracker.** There's a scheduled task
   called `job-rfp-tracker-refresh` already set up (currently paused, so it only runs
   when you trigger it) that re-searches all three categories and updates the Cowork
   artifact with fresh, ranked listings, gap analysis, and the $160K floor applied.
   You can also just ask in chat, e.g. "refresh my job tracker."
2. **Copy the results into this repo.** Ask Claude to hand you the updated `data.json`
   (or export it from the Cowork artifact), replace this repo's `data.json` with it,
   then:
   ```bash
   git add data.json
   git commit -m "Refresh listings"
   git push
   ```
   GitHub Pages updates automatically within a minute or two of the push.

If you'd rather have this fully automated later (no manual copy step), the repo still
contains a `.github/workflows/refresh.yml` and `scripts/refresh.py` from an earlier
draft that would do this via the Claude API — but that costs a small amount per run
against an Anthropic API key, which is why the manual/free approach is what's active
now. You can safely ignore or delete those two files.

## Files

- `index.html` — the page itself (password gate + tabs + rendering)
- `data.json` — the current listings; you overwrite this manually when you refresh
- `.github/workflows/refresh.yml`, `scripts/refresh.py` — unused optional automation
  (see "How to refresh" above)

## Changing the salary floor or search criteria

Just tell Claude in Cowork what to change (e.g. "raise my floor to $170K") — it updates
both the live Cowork artifact and, if you ask, the wording baked into `data.json`'s
category notes.
