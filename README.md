# Animus Requirement Pack

First-party requirement planning + materialization workflows for Animus,
released independently from the CLI binary.

Exports four workflows under the `animus.requirement/` namespace:

- `animus.requirement/draft` — start a new requirement from a prompt
- `animus.requirement/refine` — sharpen acceptance criteria
- `animus.requirement/plan` — break a requirement into candidate tasks
- `animus.requirement/execute` — materialize and dispatch those tasks

Depends on `animus.task >= 0.1.0` for the resulting task workflows.

## Install

```bash
animus pack install --name animus.requirement
# or for local dev:
animus pack install --path /path/to/animus-pack-requirement
```

## Compatibility

- `animus_core >= 0.1.0`
- `workflow_schema v2`, `subject_schema v2`

## License

Elastic License 2.0
