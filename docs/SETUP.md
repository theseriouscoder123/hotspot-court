# Setup checklist

✅ = done by Claude · ⬜ = needs you (an account login or a decision)

## 1. Local tools
- ✅ Node.js 22.20, npm 11, git, Python 3.13, Java 25, Docker, WSL Ubuntu, Ollama (`qwen3.5:4b`) are all present
- ✅ Omega CLI 1.5.0 installed (`npm i -g @future-agi/omega`), smoke-tested with `omega chat --backend echo`
- ✅ GitHub CLI 2.108 installed
- ⬜ **Install Tirion.** Run this in a new PowerShell window, *not* as administrator:
  ```powershell
  $installer = (iwr -UseBasicParsing -ErrorAction Stop 'https://raw.githubusercontent.com/tirioncode/tirion/main/install.ps1').Content; & ([scriptblock]::Create([string] $installer))
  ```
  Then open a new terminal and run `tirion`. The first run walks you through provider, model, access and SonarQube (rerun it any time with `/setup`).

## 2. Local repo
- ✅ `git init` on `main`, first commit made
- ✅ README (idea, agents, required "Tools used" section), MIT LICENSE, `.gitignore` (secrets, state and logs excluded), `.env.example`
- ✅ `src/`, `test/`, `runs/` (logs), `state/` (checkpoints), `docs/evidence/` (the 6-hour log for submission)
- ✅ `docs/TIRION_PROMPT.md`: the first prompt to give Tirion

## 3. GitHub
- ✅ Logged in with `gh auth login`
- ✅ Public repo created and pushed: https://github.com/theseriouscoder123/hotspot-court
- ⬜ Star https://github.com/future-agi/omega (needed for the HomeView draw)

## 4. SonarQube Cloud (this repo's quality gate)
- ✅ Signed up; organization `theseriouscoder123`, project `theseriouscoder123_hotspot-court`, gate: Sonar way (default)
- ✅ Import the `hotspot-court` repo. Choose **"With GitHub Actions"** (CI-based analysis), *not* Automatic Analysis. Our workflow also uploads test coverage, which the gate checks on new code.
- ✅ `SONAR_TOKEN` repo secret set. CI scan passes and the **quality gate is green** (Sonar way):
  ```powershell
  gh secret set SONAR_TOKEN
  ```
- ✅ Organization and project keys set in `sonar-project.properties`
- ✅ Turn **off** Automatic Analysis: Administration → Analysis Method
- ✅ Leave the quality gate at the default. The rules forbid changing or weakening it.

## 5. Tirion ↔ SonarQube
- ❌ **Vortex is not available on the Free plan.** It's a paid add-on (Enterprise or annual Team plan). A Tirion maintainer confirmed in [tirion discussion #4](https://github.com/tirioncode/tirion/discussions/4) that Night Shift participants can't get it, and that Tirion works normally without it. Leave the `TIRION_VORTEX_*` env vars unset.
- ⬜ Instead, add the free **SonarQube MCP server** in Tirion: `/config mcp-servers`, then **Add SonarQube**, region **EU**, organization `theseriouscoder123`. For headless runs, use a SonarQube **user** token (`tirion mcp add ... --user`).

## 6. Decisions for you (we'll settle these when we plan)
- ⬜ **Model provider** for the agents (and for Tirion). See the note below.
- ⬜ **Target repo** to put on trial. My suggestion is to fork **OWASP Juice Shop** (MIT licensed, TypeScript, deliberately vulnerable). It has plenty of hotspots, and many are *really* exploitable, so the Prosecutor can write real proof tests. Import the fork into SonarQube Cloud as a **second** project; the court reads its hotspots through the API.
- ⬜ **Where the agents run.** Omega's support for Windows is partial (its local sandbox can't block network access on Windows). We can either run with `--sandbox none` natively or run inside WSL Ubuntu, which is already installed. I lean towards WSL for the 6-hour run.

### Note on model choice
The local `qwen3.5:4b` is free, but it's too weak to write reliable exploit tests and fixes. A cheap hosted model (for example, a Claude Sonnet or Haiku model, or a GPT mini model) will give far better verdicts. Estimate: about 40 trials × 4 agents, roughly a few dollars for the whole 6-hour run on a small model. Cap the budget in Omega either way.

## 7. Rules to remember
- All agent code must be written **with Tirion** during the hackathon. Screen-record those sessions.
- The 6-hour run is unattended: answering an agent's question counts as touching it.
- No secrets in git: `.env` is ignored, so keep it that way.
