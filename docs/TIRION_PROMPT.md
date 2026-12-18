# First Tirion prompt (Hotspot Court)

Paste this into Tirion, opened in this folder, **after** the setup checklist is done. **Screen-record the session.** The demo has to show Tirion building the project.

It's based on the official Night Shift starter prompt (copy the original from the hackathon page's "Set it up with one prompt" button if you want to compare) and adapted to Hotspot Court. It covers only the foundation; we'll plan the agents step by step afterwards.

---

```
Set up the foundation for "Hotspot Court", an Omega agent team that reviews SonarQube
Security Hotspots overnight. Read README.md first for the idea.

Requirements:
- Node.js 22+ TypeScript project in this folder (ESM). Code in src/, tests in test/.
- Install ONLY these Omega packages from npm: @future-agi/omega-core, @future-agi/omega-sdk,
  @future-agi/omega-memory. Never install anything from the @omega npm scope (unrelated third party).
- Use https://github.com/future-agi/omega as the reference, especially
  examples/cookbook/39-crash-safe-workflow (checkpoint + resume) and
  examples/cookbook/41-nightly-scheduled-agent (nightly scheduling).
- For now build only a minimal two-step Omega workflow ("clerk" then "judge") with a
  stub tool, which proves:
    1. a checkpoint is saved to state/ after every step (write .tmp then rename),
    2. killing the process mid-run and restarting resumes from the last saved step
       without repeating finished steps,
    3. every step is written as a timestamped JSON line to runs/<run-id>.log.
- Read the model from the OMEGA_MODEL env var (load .env; see .env.example).
- Add a test runner with coverage output at coverage/lcov.info, and npm scripts:
  start, test, test:coverage.
- Write tests for the checkpoint/resume logic.
- Keep the SonarQube quality gate passing: no new issues, coverage on new code.

Plan first and show me the plan, then build.
```
