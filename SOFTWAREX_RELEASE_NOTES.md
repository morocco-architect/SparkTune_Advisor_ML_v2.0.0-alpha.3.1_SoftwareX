# SoftwareX release notes - v2.0.0-alpha.3.1

This archive is synchronized with the SoftwareX manuscript regenerated on 2026-08-11.

Key reproducibility facts:

- package tests: 45 passing;
- final benchmark protocol: one Parquet write action, no post-write count;
- 138 real run metric files audited in the working research repository;
- 81 clean write-only runs retained for the publication feature-store audit;
- 16 distinct scenarios and 7 effective configurations;
- ML publication training intentionally abstains because the default minimum is 20 distinct scenarios;
- cost and OOM targets are constant and are not presented as validated predictive models;
- repeated empirical claims are limited to Spark 3.5.7 under WSL Ubuntu `local[4]`;
- executor-memory/core optimization is suppressed for local-mode candidates;
- no setting is automatically deployed.

The compact archive contains machine-readable summary evidence rather than large raw Spark event logs. Raw event logs should be deposited separately with checksums if required by the final repository/data policy.
