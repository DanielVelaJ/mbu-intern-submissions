# MBU Intern Submissions

This repository holds dataset kits and outputs produced by interns. The CLI tools live in a separate repository but can be installed from this repo using requirements.txt.

## Quick start (interns)

1) Create a virtual environment and install the MBU tools
```bash
python -m venv .venv
# Windows PowerShell
. .venv\Scripts\Activate.ps1
# macOS/Linux
# source .venv/bin/activate

pip install --upgrade pip
pip install -r requirements.txt

# Verify CLI is available
mbu --help || python -m mbu_dataset_standardization.cli --help
```

2) Fetch data for your assigned kit
```bash
# From the kit directory (contains kit.yaml)
cd mbu_outputs/<dataset_slug>

# Kaggle datasets require environment variables
# Windows PowerShell
$env:KAGGLE_USERNAME="your_kaggle_username"
$env:KAGGLE_KEY="your_kaggle_api_key"
# macOS/Linux
# export KAGGLE_USERNAME="your_kaggle_username"
# export KAGGLE_KEY="your_kaggle_api_key"

mbu fetch --dataset-dir . || python -m mbu_dataset_standardization.cli.fetch --dataset-dir .
```

3) Prepare annotations
```bash
# Edit and run the script to generate JSONL files from raw data
python prepare_annotations.py
```

4) Commit your work
```bash
git checkout -b assign/<dataset_slug>
git add .
git commit -m "Standardize <dataset_slug>"
git push origin assign/<dataset_slug>
```

## Notes
- If `mbu` command conflicts with a different global tool on your PATH, prefer:
  - `python -m mbu_dataset_standardization.cli ...`
- Kaggle credentials are ENV-ONLY; do not commit secrets.
- For HuggingFace gated datasets, request access or authenticate with `huggingface-cli login`. 
