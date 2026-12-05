# Sample output — Power BI PBIP Release Gate (example)

> Example report on a fictional PBIP project. Not a real deployment result.

## Verdict: CONDITIONAL GO

## Blockers (1)

1. **Hard-coded workspace ID** — `deployment.json` references the dev workspace ID.
   Evidence: `deployment.json`, line 4. Fix: parameterise the workspace ID per environment. Owner: release engineer.

## Warnings (2)

1. No rollback evidence supplied for the last production promotion.
2. One data source uses a hard-coded server name in `datasource.json`.

## Rollback checklist

- [ ] Keep the previous PBIP version tagged before promotion.
- [ ] Confirm the rollback owner and the restore steps.
- [ ] Re-run this gate after fixing the blocker.

## Remediation

Fix the blocker, re-run the gate, and promote only on a GO or a CONDITIONAL GO with all blockers closed.
