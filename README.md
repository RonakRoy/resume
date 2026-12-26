# resume
TeX resume template (based on [jakegut/resume](https://github.com/jakegut/resume)) and TeX file autogenerator that ingests YAML CV. Built to allow shared source of CV data for my personal website and resume.

## Setup
To set up the Python virtual environment (imcludes PyYAML)
```bash
cd resume
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

## Usage
To create a resume PDF from CV data
```bash
source .venv/bin/activate
python3 generate_resume.py --cv-yaml path/to/cv.yml --output path/to/output.pdf
```
