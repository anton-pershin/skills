---
name: hydra-repo
description: Use when creating a hydra-backed repository
compatibility: opencode
---

# Hydra repository

This is a python repository relying on executable scripts configured via hydra and structured in a specific way.

The hydra repo template can be found at `template-hydra-project/`.

## Repository structure

- `config/` - directory with hydra configs
- `docs/` - directory with documentation
- `project_name/` - directory with python source codes (should be renamed according to the project name)
- `project_name/scripts` - directory with executable scripts (i.e., they are expected to be executed from the command line like `python project_name/scripts/main.py ...`); for the sake of convenience, we keep `main.py` there but it can be renamed based on the repo needs
- `project_name/utils` - directory with utils
- `pyproject.toml` - python package configuration
- `requirements.txt` - main requirements file for users
- `requirements_dev.txt` - additional requirements file for developers
- `run_linters.sh` - script for running linters
- `tests/` - directory with tests

All the code structure is expected to be documented well in `README.md` and `docs/`.
It is normal for hydra repos to have multiple entry points (all of them are called "executable scripts" and are located in `project_name/scripts`).
Depending on the task, one or another executable script will be invoked.

## Hydra configs

- Any executable script is configured via hydra in `config/config_XXX.yaml`
- In general, all the user-specific fields (API tokens, paths etc.) should be stored in enviroment variables which are copied to the hydra-level variables in `config/user_settings/user_settings.yaml`.
- No matter what constants/literals are used, they should be taken from configs. Object construction can be made via `hydra.utils.instantiate` but we use it only with simple classes (i.e., not derived from some base class).

## Typical user workflow

- Set up the environment and enviroment variables
- Run the executable script: `python project_name/scripts/XXX.py`
- Run tests: `pytest`

## Typical developer workflow

- Create a local git branch
- Write the code and make occassional commits to the local branch.
- Run the linters: `./run_linters.sh`.
- Use type hints, their use is necessiated by linters
- Run tests: `pytests`
- Update `README.md` and `docs/` when new functionality is added or there is outdated information

