```bash

git clone git@github.com:fastapi/full-stack-fastapi-template.git full-fastapi

# Change copy .env.example to .env and update values

# Start database using docker
cd full-fastapi && docker compose up db prestart

# Or localhost, if already have database just run this scripts to migrate data
cd full-fastapi/backend/ && uv sync && source .venv/bin/activate && chmod +x ./scripts/prestart.sh && ./scripts/prestart.sh

# Script to generate SECRET_KEY
cd full-fastapi/backend/ && uv sync && source .venv/bin/activate && python -c "import secrets; print(secrets.token_urlsafe(32))"

# Check the version of bcrypt and passlib
python -c "import bcrypt, passlib; print(bcrypt.__version__, passlib.__version__)"
# 4.3.0 1.7.4
# Optional already fixed from bcrypt==4.3.0
# uv add "bcrypt==4.0.1"

# Start backend api
cd full-fastapi/backend/ && uv sync && source .venv/bin/activate && fastapi dev app/main.py

# Optinal test api
cd full-fastapi/backend/ && uv sync && source .venv/bin/activate && ./scripts/test.sh

# Start frontend
cd full-fastapi/frontend/ && bun install && bun dev

```
