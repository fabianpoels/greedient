FROM python:3.13-slim-bookworm

# Install uv — official method via Astral's maintained image
COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv

# System dependencies useful during development
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    git \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

ENV UV_PROJECT_ENVIRONMENT=/opt/venv \
    UV_COMPILE_BYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

WORKDIR /workspace/backend

# Source code is volume-mounted at runtime — do not COPY here.
# uv sync runs in postCreateCommand after the workspace is mounted.

EXPOSE 8000

# Keeps container alive until VS Code attaches.
# Replaced with the real uvicorn command once the project is scaffolded.
CMD ["sleep", "infinity"]