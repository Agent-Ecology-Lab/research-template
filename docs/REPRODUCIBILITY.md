# Reproducibility record

Complete this record for the released project. Use actual commands and observed outputs, not aspirational instructions.

## Environment

Record the operating system, language/runtime version, dependencies or lockfile, hardware where relevant, and external model/API versions. Document model identifiers and relevant generation settings. Do not commit credentials.

## Data

Describe the original source, version, access process, preprocessing, exclusions and split construction. Identify any data that cannot be redistributed. Record provenance in the example CSV after replacing its sample row.

## Small reproduction

Provide the exact installation and execution commands for the smallest meaningful experiment. State which result it verifies, the expected output files, approximate runtime and cost, and whether it requires paid API calls. Never silently start a full expensive experiment as a quickstart.

## Main reproduction

List the configurations, seeds, number of independent units, stopping rules and aggregation procedure. Map each table or figure to a command or analysis script. Separate exploratory and confirmatory analyses where that distinction applies.

## Observed result

Record the commit, environment, date, actual outputs and tolerances. For nondeterministic APIs, describe which aspects should be statistically consistent instead of promising identical text.

## Known limits

Explain unavailable data, external services that may change, incomplete results and the effect of those limits on the reproducibility claim.
