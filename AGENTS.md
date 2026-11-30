# AGENTS.md — BlitzHash Free Launch Kit

Instructions for AI coding agents (Cursor, Claude Code, Codex, Copilot, Windsurf, Gemini, Qoder and others).

**Which case are you in?**

- **You were given this repo's link to help a user pick free tiers / plan a launch stack for their project** → follow [Use the kit for a project](#use-the-kit-for-a-project), every step.
- **You are adding or updating entries in this repo** → skip to [Working on this repo](#working-on-this-repo).

---

## Use the kit for a project

**Do not stop after printing the list.** The job is done when you have matched the kit to the project's actual stack, told the user which free tier each piece can run on and which limit it hits first, and saved a short plan the user can keep. Finish every step and the [Definition of done](#definition-of-done).

What it is: a curated, dated list (70 entries, verified 2026-11-19; check `bin/free-launch-kit.mjs --help` for the current date) of free tiers for founders building with AI tools, each with "what you get at $0" and "what hits first", linked to the vendor's official pricing page. Data: [`data/kit.json`](data/kit.json). CLI: Node 18+, no install, no keys. Nothing is installed into the host project.

### Step 0 — Ground rules

1. The kit's numbers come from official pages on the verification date. Pricing changes: before the user commits to a plan, open the entry's `pricing` link and confirm the number. Never invent or round numbers.
2. This procedure only reads the project. The one optional file it adds is `docs/FREE-TIER-PLAN.md` (or wherever the user wants it). No code or dependency changes.

### Step 1 — Detect the project's stack

```bash
cat package.json 2>/dev/null | head -60     # frameworks, SDKs (supabase, firebase, stripe, resend, openai...)
ls supabase firebase.json wrangler.toml netlify.toml vercel.json Dockerfile fly.toml render.yaml railway.json 2>/dev/null
grep -rhoE "process\.env\.[A-Z0-9_]+|import\.meta\.env\.[A-Z0-9_]+" --include=*.{js,ts,tsx,jsx,mjs} . 2>/dev/null | sort -u | head -40   # names only, hints at services
```

List each need: hosting, database, auth, email, storage, monitoring, security, AI APIs, analytics, background jobs, payments/forms.

### Step 2 — Query the kit

```bash
npx -y github:blitzhash360-web/blitzhash-free-launch-kit --list                 # categories
npx -y github:blitzhash360-web/blitzhash-free-launch-kit database --json        # one category
npx -y github:blitzhash360-web/blitzhash-free-launch-kit --search supabase      # search
```

Categories: `builders, hosting, database, auth, email, storage, monitoring, security, ai, analytics, jobs, extras`. Each JSON entry has `name`, `url`, `pricing`, `free`, `hitsFirst`.

### Step 3 — Match and explain

For each need from Step 1: the service the project already uses (and its kit entry, if listed) or 1–2 kit options; what the free tier gives; **what hits first** for this app (e.g. a daily email cap on launch day, a database that pauses after inactivity); and when they would need to pay. Flag needs with no free option in the kit.

### Step 4 — Save the plan (if the user wants a file)

Write `docs/FREE-TIER-PLAN.md` with a table: Need | Service | Free tier | Hits first | Pricing link | Verified on (kit date). Keep it to what you confirmed.

### Step 5 — Verify

Every row links an official `pricing` URL from the kit; numbers match the kit text exactly; `git diff --stat` shows only the plan file (or nothing).

### Definition of done

- [ ] Project needs listed from its real code/config
- [ ] Each need matched to kit entries with free limits and "hits first" in plain English
- [ ] User reminded to confirm prices on the linked pages; plan saved if wanted; no code changed

---

## Working on this repo

- Entries live in `data/kit.json`; the README list between the `kit:start`/`kit:end` markers is generated: **edit the JSON, then run `npm run build`**. Never hand-edit the generated list.
- Rules for entries are in [CONTRIBUTING.md](CONTRIBUTING.md): official pricing page required, never invent numbers, own words, neutral tone, no affiliate links.
- Before committing: `npm test`, `npm run check` (README in sync with the JSON). CI also runs a link check (`lychee.toml`).
