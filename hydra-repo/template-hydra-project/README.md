# template-hydra-project
A template for any hydra project

## Getting started

1. Create a virtual environment, e.g.
```bash
conda create -n myenv python=3.12
conda activate myenv
```
2. Install necessary packages
```bash
pip install -r requirements.txt
```
3. Set up enviroment variables required by `/config/user_settings/user_settings.yaml`
4. Run one of the scripts `/project_name/scripts/XXX.py` and do not forget to modify the corresponding config file in `/config/config_XXX.yaml'
```bash
python project_name/scripts/XXX.py
```

## Scripts

### `main.py`

Does XXX

#### Configuration

1. Set up your environment variables (all the required ones are listed in `user_settings.yaml`).
2. In `config_main.yaml`, modify:
   - ...

#### Output

Creates XXX
