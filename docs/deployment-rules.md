# Deployment rules per environment (US-04)

## Purpose

Some values must change between stages. Here, the data source of the semantic model is not the same in TEST and in PROD. A **deployment rule** lets the deployment pipeline apply the right value automatically when content is deployed to a stage, so nobody edits it by hand in production.

## The rule

| Item | Value |
|---|---|
| Deployment pipeline | `BI_Project5_Pipeline` |
| Item concerned | Semantic model `StarSchemaDemo` |
| Rule type | Data source rule |
| Data source | SQL Server, server `localhost` |
| Value in DEV | Database `adventureworks2022` (no rule, value kept from the source) |
| Value in TEST | Database `AdventureWorks2022_TEST` |
| Value in PROD | Database `AdventureWorks2022_PROD` |

## Why this rule exists

- Without the rule, the data source from DEV would be copied to TEST and PROD at each deployment, so all three environments would read the same database.
- Someone would have to edit the connection by hand after every deployment, which is slow and a source of errors, especially in production.
- With the rule, the pipeline replaces the database automatically at deployment, so each environment always uses its own value.

## How it was configured

1. Open the deployment pipeline `BI_Project5_Pipeline` in the Power BI service (Deployment pipelines).
2. Take over the semantic model `StarSchemaDemo` in the TEST workspace (Settings, Take over), because deployment rules can only be created by the owner of the item.
3. On the **Test** stage, open **Deployment rules**, select the semantic model `StarSchemaDemo`, then **Data source rules** and **Add rule**.
4. From `adventureworks2022;localhost`, to **Other**: server `localhost`, database `AdventureWorks2022_TEST`. Save.
5. Deploy Development to Test.
6. Repeat on the **Production** stage (take over the model in the PROD workspace first). The rule replaces the source as it exists in the previous stage (TEST) with server `localhost`, database `AdventureWorks2022_PROD`. Save.
7. Deploy Test to Production.

## Verification

After redeploying, each environment was checked in the workspace lineage view (SQL Server source details):

| Environment | Expected database | Observed database | Result |
|---|---|---|---|
| TEST | `AdventureWorks2022_TEST` | `AdventureWorks2022_TEST` | OK |
| PROD | `AdventureWorks2022_PROD` | `AdventureWorks2022_PROD` | OK |

Screenshots: `docs/img/rule-test.png`, `docs/img/rule-prod.png`, `docs/img/check-test.png`, `docs/img/check-prod.png`.

## Notes and lessons learned

- A rule only applies at deployment time. After creating or changing a rule, the content must be redeployed.
- Only the owner of the semantic model can create rules. Otherwise Power BI shows "You are not the owner of this item" and the rule section is disabled.
- A rule for a stage starts from the source as it exists in the previous stage. In PROD, the rule failed with "rule property no longer exists" while it still pointed to the original DEV source, because TEST had already been changed by its own rule.
- The new databases must have the same tables and columns as the original, otherwise refreshing the model fails after deployment.
- The server is `localhost`, so refreshing the data in the cloud needs an on-premises data gateway. In the lineage view, the connection status shows "cannot connect" and the last refresh shows a warning because no data gateway is installed. The rule and the deployment still work, only the data refresh does not.
- Related tasks: US-02 (workspaces, #3), US-03 (Deployment Pipeline, #4) and US-05 (checks before going to production, #6).
- Reference: Microsoft Learn, *Deployment rules* (deployment pipelines).
