
## Power BI Environments

The project uses three separate Power BI workspaces,
following the DEV / TEST / PROD convention.

| Environment | Workspace name | Purpose |
|---|---|---|
| Development | DEV | Report development |
| Testing | TEST | Report validation |
| Production | PROD | Final validated reports |

### Workspace Configuration

- DEV workspace
- TEST workspace
- PROD workspace


## Deployment Pipeline

- **Pipeline name:** BI_Project5_Pipeline
- **Stages:** Development (DEV) → Test (TEST) → Production (PROD)
- **Deployed items:** StarSchemaDemo (report) + StarSchemaDemo (semantic model)

```mermaid
flowchart LR
    A[Power BI Desktop<br/>PBIP in Git] -->|Publish| B[DEV<br/>Development]
    B -->|Deploy| C[TEST<br/>Test]
    C -->|Deploy| D[PROD<br/>Production]
```

### First deployment (v1.0) — 05/12/2026
| Step | Action | Result |
|---|---|---|
| 1 | Publish report from Desktop to DEV | ✅ 2 items in DEV |
| 2 | Deploy DEV → TEST (19:44) | ✅ Report OK |
| 3 | Deploy TEST → PROD (19:49) | ✅ Report OK  |
| 4 | Refresh semantic model in PROD | ✅ Report OK |

**Issue found:** the pipeline deploys model metadata but does not recalculate data.
A new relationship (SalesOrderDetail → Product) was "not calculated" in PROD.
**Fix:** refresh the semantic model in the target stage after each model change.
### Capacity and Licensing

- Power BI account license: Power BI Premium Per User (PPU)
- Workspace capacity: 
- Deployment Pipelines availability : ready

### Permissions

The project owner must have the Admin role
on all three workspaces. ==> done 
