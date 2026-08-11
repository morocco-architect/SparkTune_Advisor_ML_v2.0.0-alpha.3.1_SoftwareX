# Changelog

## 2.0.0-alpha.3.1 - SoftwareX candidate refresh (2026-08-11)

- froze evidence-aware Rules-only semantics after repeated write-only validation;
- reconstructs Spark 3.5 effective defaults and preserves `spark.master` / deploy mode;
- uses AQE-aware partition mismatch evidence instead of static configuration alone;
- keeps JavaSerializer and task-duration skew as diagnostic context without unconditional Kryo/skewJoin actions;
- suppresses executor-memory escalation and optimizer executor sizing for `local[*]` runs while retaining spill evidence;
- aligns feedback features with the validated configuration that was actually re-run;
- adds `input_rows` and workload one-hot features for generated workloads;
- decouples AQE and skewJoin dimensions in Bayesian search;
- adds held-out filtering and distinct-scenario minimums before model training;
- replaces the benchmark double-action protocol with a single Parquet write action;
- upgrades the SQL join benchmark to a two-dimension-table shuffled-join workload;
- removes obsolete pilot model/results artefacts from the compact SoftwareX source archive;
- adds SoftwareX evidence summaries and publication-history builder;
- package test suite: 45 passing tests.

## 2.0.0-alpha.3

Initial hybrid rule/ML/LLM research prototype and pilot infrastructure.
