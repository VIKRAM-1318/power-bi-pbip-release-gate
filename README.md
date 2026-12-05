# Power BI PBIP Release Gate

Reduce Power BI release surprises with an evidence-based PBIP package and deployment-readiness gate.

> **Agensi skill:** [power-bi-pbip-release-gate on Agensi](https://agensi.io/skills/power-bi-pbip-release-gate) — $12, one-time.
> The full skill lives on Agensi. This repo is the public companion: an overview, a worked sample, and the decision it produces.

## The problem

PBIP releases fail on things a checklist misses: hard-coded environment settings, missing source dependencies, no rollback plan — and the failure is discovered in production, not in review.

## Who it is for

- Power BI developers and BI consultants promoting PBIP projects dev → test → production
- Analytics engineers who need a traceable release decision, not a gut feeling

## What you get

From the Agensi skill, a read-only review of your PBIP package for structural completeness, environment-specific configuration, source dependencies and release evidence, producing a traceable verdict:

- **GO** — ready to promote
- **CONDITIONAL GO** — promote with named remediation
- **HOLD** — do not promote, with owner-ready remediation actions

It does not publish to Power BI Service or validate tenant-side deployment pipelines.

## Worked sample output (example)

See [examples/sample-output.md](examples/sample-output.md) for a full example: a CONDITIONAL GO with 1 blocker (hard-coded workspace ID), 2 warnings, and a rollback checklist.

## How to use it

1. Get the skill on Agensi: https://agensi.io/skills/power-bi-pbip-release-gate
2. Supply the PBIP project and the source/target environment names.
3. Ask your agent: "Run a strict Power BI PBIP release gate."
4. Act on the remediation list, then re-run before promotion.

Requires: Power BI PBIP project files. Static inspection only; no tenant, workspace, gateway or credential access.

## Related skill

Start with the free preflight: [Power BI Refresh Policy Preflight](https://agensi.io/skills/power-bi-refresh-policy-preflight) — check your incremental-refresh configuration first, then run this release gate.

## Project structure

```text
README.md
LICENSE
.gitignore
SKILL.md
CHANGELOG.md
examples/
  sample-output.md
```

## About the author

**Vikram R** — Data Analyst & AI Tools Builder

- GitHub: https://github.com/VIKRAM-1318
- LinkedIn: https://www.linkedin.com/in/vikram1318
- Agensi creator page: https://www.agensi.io/creators/agensi-io-creators-vikram-r

## License

MIT — see [LICENSE](LICENSE).
