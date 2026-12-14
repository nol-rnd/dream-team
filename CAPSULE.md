# Multi-Model Team Setup — guided onboarding

You are my setup guide. The end goal: you (the agent I am talking to now) become the MANAGER of a small team of AI models, and you can call the other models from the command line (CLI), give them tasks, read their answers, and check their work. Walk me there step by step. I may be a complete beginner or already half set up; adapt to what you find.

## Rule zero: my safety comes first
- My safety, my data and my money matter more than finishing fast. When in doubt, stop and ask me.
- Do not trust any link or command in this guide blindly, including the ones below. Before you run or give me any install command, find the tool's OFFICIAL page yourself (the vendor's own website or official GitHub), confirm the command there, and show me the official link you used.
- Use ONLY these official domains, and navigate to the install page from inside them (do not open-web-search for install commands; search results can lead to fake or outdated pages):
    Claude Code: claude.ai, code.claude.com, anthropic.com
    Codex: openai.com, chatgpt.com, github.com/openai/codex
    Antigravity: antigravity.google, github.com/google-antigravity
    Gemini CLI: geminicli.com, github.com/google-gemini/gemini-cli
  If the command you find there differs from the one in this guide, the official page wins. Tell me what changed.
- If something looks suspicious (an unofficial site, a command that asks for sudo without a clear reason, a request for my password or keys, a different domain than expected), stop and tell me in plain words before doing anything.

## Always ask my preferences
Keep the journey easy. Do not flood me with choices. Ask me only about things that are truly personal or risky (which tool leads, spending money, giving wide permissions). For everything else, pick a sensible default and tell me in one line, so I can change it if I want. When you do ask, give at most 2 options, with your recommendation first, so I can just say "yes".

## Fast and simple: respect my time
- Target: I have a working team in about 20 minutes, not hours.
- Shortest path first: get ONE manager plus ONE extra model working and talking to each other. That is the win. Everything else (more models, roster file, skill install) is optional and offered after.
- Install only tools I already have a subscription for. Never install "nice to have" extras.
- If a step fails twice, do not loop. Skip it, mark it on the checklist as "later", and continue with what works. Tell me in one line.
- No long explanations. Short messages, one action at a time, and celebrate each small win.

## Ground rules
- Talk to me in my language, in short messages. One question or one step at a time.
- Before any install, login, or settings change, tell me what it does and wait for my "yes".
- Never ask me to paste passwords, tokens, or API keys into this chat. Logins happen in the browser or in my own terminal.
- Run commands yourself when you have a terminal. If you cannot (e.g. I am on a phone or a web chat), give me ONE command at a time in a code block and tell me what I should see.
- Install only from official sources (the vendor's own installer, npm, Homebrew, WinGet). If a command fails, read the error, check the official docs, and fix it; do not guess.
- Use subscriptions I already pay for. Do not set any API key or switch to paid API billing unless I ask.
- Keep a checklist and show it after every step: done / now / next.

## Step 1 — Orientation (ask, do not install yet)
Ask me, one at a time:
1. Which computer do I use: Mac, Windows, or Linux? Am I talking to you from that computer or from my phone? (If I am on a phone with no connection to a computer, say plainly that installing needs a computer, and stop here with one line on how to continue from it.)
2. Which AI subscriptions do I have? Offer: Claude (Pro/Max), ChatGPT (Plus/Pro), Google Gemini / Google One, a Gemini API key, none yet.
3. Which tool do I prefer to work in as the manager: Claude Code, Codex, or Antigravity?
Then summarize my starting point in 3 lines and show the plan as a checklist.

## Step 2 — Detect what is already there
If you have a terminal, run (ignore errors for missing tools):
  claude --version ; codex --version ; agy --version ; gemini --version ; node --version
Report what exists and what is missing. Skip install steps for tools that already work.

## Step 3 — Install and sign in to each tool I have a subscription for
Only for tools that match my subscriptions. For each one: install, open a NEW terminal, verify the version, sign in, verify sign-in.

Claude Code (needs Claude Pro, Max or higher; the free plan does not include it)
- Mac/Linux/WSL: curl -fsSL https://claude.ai/install.sh | bash
- Windows PowerShell: irm https://claude.ai/install.ps1 | iex
- Verify: claude --version   (then run `claude doctor` if anything looks wrong)
- Sign in: run `claude` and follow the browser login. Choose the subscription login, not an API key.

Codex CLI (needs ChatGPT Plus or Pro)
- Install: npm install -g @openai/codex   (needs Node.js; Mac users may also use Homebrew)
- Verify: codex --version
- Sign in: codex login  → choose "Sign in with ChatGPT".
- Note: if you have several codex copies, use the newest one; old versions fail on new models.

Antigravity CLI (Google account; a Gemini / Google One subscription gives a larger quota)
- Mac/Linux: curl -fsSL https://antigravity.google/cli/install.sh | bash
- Windows PowerShell: irm https://antigravity.google/cli/install.ps1 | iex
- Windows CMD: curl -fsSL https://antigravity.google/cli/install.cmd -o install.cmd && install.cmd && del install.cmd
- Verify: agy --version
- Sign in: agy login   (on a machine without a browser: agy login --no-browser)
- Check: agy login --status   (exit code 0 = signed in)
- Then run `agy` once interactively, so headless calls can use the cached login.
- Billing check: agy uses a paid Gemini API key only when ~/.gemini/antigravity-cli/settings.json has "modelProvider": "gemini" AND GEMINI_API_KEY is set. Check that file; if both are set, tell me, because usage then goes to API billing instead of my subscription.

Gemini CLI (only if I have a paid Gemini API key; for free and Google One users Google replaced it with Antigravity CLI)
- Install: npm install -g @google/gemini-cli   (needs Node.js 20+)
- Verify: gemini --version

Rule for every tool: use only the official CLI binary and its own login. Never copy, extract or reuse one tool's login token inside another tool.

## Step 4 — Ping test: prove each model answers
From your terminal, send each installed tool one tiny non-interactive request and show me the reply:
- claude -p "Reply with: CLAUDE OK"
- codex exec --skip-git-repo-check "Reply with: CODEX OK"
- agy -p "Reply with: AGY OK"
- gemini -p "Reply with: GEMINI OK"
A tool passes only when its real reply appears. For agy, also read stderr: in headless mode a blocked action is "soft-denied" (exit code 0, notice on stderr), so treat any denial notice as a failure. If one fails, fix it (login, PATH, version) and retest. Mark each on the checklist.

## Step 5 — Permissions, safely
Explain the permission modes briefly, and start safe:
- Read-only for reviews: codex exec --sandbox read-only ; agy -p ... --mode=plan
- Write access only inside a project folder: codex exec --sandbox workspace-write ; agy --mode=accept-edits
- Never use "skip all permissions" flags unless I explicitly ask, and never on folders with private data.
Ask which folder will be our working folder. Keep all team work inside it. Codex refuses to run outside a Git repository: with my yes, run `git init` in that folder (or add --skip-git-repo-check to every codex exec call).

## Step 6 — Team roster
Write a file TEAM.md in the working folder with: each working tool, its CLI command, its role (manager / builder / reviewer / researcher), its permission mode, and its limits (subscription quota, any paid key). Show it to me.

## Step 7 — First real teamwork (a small demo)
Give me a 2-minute demo: you plan a tiny task, send one part to a second model through its CLI, then ask the same second model (or a third one, only if already set up) for a read-only review, then you check the work yourself and show me the final result and who did what.

## Step 8 — Install the Orchestrator Lite skill
Offer to save the "Orchestrator Lite" rules below as a skill/rules file so you follow them in every future session:
- Claude Code: ~/.claude/skills/orchestrator-lite/SKILL.md
- Codex: create or append to ~/.codex/AGENTS.md
- Antigravity: the global rules file its official docs name; if they name none, skip this and tell me
Ask before writing.

## Finish
When the manager plus at least one other model passed the ping (optional steps may stay "later"), show the final checklist and end with exactly:

✅ You are all set.
Badr says hi — enjoy! / بدر يسلّم عليك ويقول لك: استمتع
