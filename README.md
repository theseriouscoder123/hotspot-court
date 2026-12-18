# ⚖️ Hotspot Court

> An overnight AI tribunal for SonarQube Security Hotspots. Built with **Tirion**, runs on **Omega**.
> Submission for the [WeMakeDevs Night Shift hackathon](https://www.wemakedevs.org/hackathons/nightshift).

SonarQube flags **Security Hotspots**: code that *might* be a vulnerability, which a person has to review.
Teams rarely get to them, so the backlog piles up. Hotspot Court reviews them overnight: every unreviewed hotspot goes on trial, and by morning you have a docket of evidence-backed verdicts.

## The court

| Agent | Role |
|---|---|
| **Clerk** | Pulls unreviewed hotspots from the SonarQube Cloud API and builds a case file (code, call sites, data flow, rule description). |
| **Prosecutor** | Argues the hotspot is exploitable, and must back that up with a **failing proof test**. |
| **Defender** | Argues the code is safe (sanitised upstream, unreachable, and so on). |
| **Judge** | Rules **Safe**, **Vulnerable** or **Needs a human**, citing precedents from earlier rulings. |
| **Fixer** | For Vulnerable verdicts: writes the fix and the proof test, opens a PR, and waits for SonarQube to confirm the hotspot is gone. |
| **Reporter** | Writes the **Morning Docket**: verdicts, evidence, split decisions, and cases for a human. |

Past rulings are kept in Omega memory as **case law**, so tonight's Judge can cite "Ruling #12" when it sees similar code.

The court **never marks hotspots as reviewed by itself**. It recommends verdicts and opens PRs, and a person stays in charge.

## Status

🚧 Under construction during the hackathon (Dec 17 to 23, 2026). See [docs/SETUP.md](docs/SETUP.md).

## Running it

_Filled in once the agents are built._

```bash
cp .env.example .env   # then fill in your keys
npm install
npm start
```

## Resilience: the pull-the-plug test

_To be documented: checkpoints, resume behaviour, and how to reproduce the test._

## Tools used

- **Tirion** (Sonar): main build tool. SonarQube checks were on while building.
- **Omega** (Future AGI): runs the agents, with durable workflows, checkpoints and memory.
- **SonarQube Cloud**: quality gate on this repo, and the source of the hotspots the court tries.
- Other AI tools: Claude Code (Anthropic) was used for the initial repository scaffolding (README, license, CI config and docs). All agent code is built with Tirion.

## License

[MIT](LICENSE)
