# Research project template

A starting structure for reproducible research on agents and multi-agent systems at Agent Ecology Lab.

This repository contains documentation and experiment templates. It does not include a trained model, a benchmark result, or a claim about a particular method.

## Start a project

Use this repository as a template. Replace this README with your project's actual name, scientific question and contribution. Keep the scope of the claim matched to the evidence available.

| File | Purpose |
|---|---|
| `docs/REPRODUCIBILITY.md` | Environment, data access and exact reproduction steps |
| `docs/REPORTING.md` | Evaluation protocol, budgets, baselines and limitations |
| `templates/EXPERIMENT_CARD.example.yaml` | A structured record for each experiment |
| `templates/DATA_PROVENANCE.example.csv` | Data origins and permitted uses |
| `templates/CITATION.cff.example` | Citation skeleton; activate only after filling real metadata |

## Minimum README for a real project

1. State the research question and the conditions under which it matters.
2. Explain the method and identify what is implemented here.
3. Provide environment setup and one small, real command that exercises the released implementation.
4. Explain data access and preprocessing. Do not imply restricted data are included.
5. Link the evaluation protocol, baselines, costs and expected outputs.
6. Link the paper or preprint when one is publicly available; accurately label its status.
7. Describe limitations, known failures and what has not been reproduced.
8. Give the correct license, citation and issue-reporting instructions.

When turning this into a project, remove instructions that are no longer relevant and fill all example fields. Do not preserve fake results or placeholder publication links.

## Suggested structure when actual code is added

Use `src/` for the implementation, `configs/` for experiment settings, `scripts/` for real runnable entry points, and `tests/` for behavior that needs verification. Create directories when there are files to put in them. Keep large datasets, model weights and raw logs outside ordinary Git history, with documented retrieval instructions.

## License

The supplied scaffold is MIT licensed. Project code, datasets, papers and third-party materials need their own accurate licensing and attribution. Do not automatically relabel an existing research project with the scaffold license.

## Lab

[Agent Ecology Lab Website](https://agent-ecology-lab.github.io/) · [GitHub Organization](https://github.com/Agent-Ecology-Lab)
