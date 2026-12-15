# Agent experiment reporting guide

Use the parts that apply to the project; remove irrelevant sections.

## Problem and authorization

Specify the principal's objective, the agent's authorized action space, constraints, available information and interaction horizon. Separate task completion, decision quality and delivered utility when they answer different questions.

## Environment and evaluation

Document initial conditions, observations, opponents or counterparties, environment changes, randomization, datasets and exclusions. Define every metric and the unit of analysis. A trajectory step is not automatically an independent observation.

## Comparisons

State baseline policies and why they are informative. Record comparable information, time, token and monetary budgets. Distinguish environment effects, search/compute effects and model or policy changes.

## Evidence

Report estimates with uncertainty where appropriate, independent runs or blocks, sensitivity analyses and known failures. Clearly label exploratory results. Keep raw logs and derived reports traceable to configurations and commits.

## Release boundaries

Only publish material that belongs in the release. Do not expose private conversations, credentials, unpublished collaborator information or data that cannot be redistributed. Provide a truthful method for obtaining any excluded inputs.
