python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip setuptools
pip install -r requirement.txt
pip install -r requirement-custom.txt
pip install .

