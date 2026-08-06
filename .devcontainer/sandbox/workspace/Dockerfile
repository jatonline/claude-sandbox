# Our workspace contains a minimal Ubuntu install, plus uv (with Python
# pre-installed) and Claude Code CLI. The VS Code plugin for Claude Code is
# installed via `devcontainer.json`.

# Use the latest Ubuntu LTS version
FROM ubuntu:latest

# Install dependencies and tools
RUN apt-get update \
  && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
    ca-certificates \
    curl \
    git \
    jq \
    less \
    man-db \
    nano \
    ripgrep \
    unzip \
    vim \
  && apt-get clean && rm -rf /var/lib/apt/lists/*

USER ubuntu

# Install latest versions of uv and Claude Code (as non-root user)
RUN curl -LsSf https://astral.sh/uv/install.sh | sh
RUN curl -fsSL https://claude.ai/install.sh | bash

# Python won't be downloadable within the sandbox, so download it now
RUN ~/.local/bin/uv python install 3.14

# Shorter bash prompt
RUN echo "PS1='\[\033[01;34m\]\w\[\033[00m\]> '" >> ~/.bashrc

# Setup workspace directory after installing software, so the above layers
# remain cached if we change the below
USER root
RUN mkdir /sandbox
WORKDIR /sandbox

# Run in container as user, not root
USER ubuntu

# Don't exit, allowing VS Code to connect to the workspace
CMD ["sleep", "infinity"]
