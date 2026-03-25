Build Command:
pip install -r requirements.txt

Start Command:
gunicorn app:app --bind 0.0.0.0:$PORT --workers 1 --threads 8 --timeout 120

This panel now creates a per-account virtual environment in instances/<uid>/.venv
and installs these account libraries automatically before starting each bot:
- protobuf
- protobuf_decoder
- psutil
- pycryptodome
- PyJWT
- requests

If a top-level requirements.txt exists, those packages are also copied into each account's own requirements.txt.
