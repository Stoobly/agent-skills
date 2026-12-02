# Installation

## How do I install stoobly-agent?

### Option 1: Install with pipx (recommended)

**Prerequisites:**
- Python 3.12, 3.13, 3.14, or 3.15

**Install pipx:**

macOS:
```bash
brew install pipx
pipx ensurepath
source ~/.bashrc
```

Linux:
```bash
python3 -m pip install --user pipx
python3 -m pipx ensurepath
source ~/.bashrc
```

**Install stoobly-agent:**
```bash
pipx install stoobly-agent --python python3
```

**Verify:**
```bash
stoobly-agent --help
```

More details: [Installation with pipx](https://docs.stoobly.com/getting-started/install-and-run/installation-with-pipx)

---

### Option 2: Install with uv

**Prerequisites:**
- None. uv downloads Python 3.12, 3.13, 3.14, or 3.15 if one isn't available.

**Install uv:**

macOS:
```bash
brew install uv
uv tool update-shell
source ~/.bashrc
```

Linux:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv tool update-shell
source ~/.bashrc
```

**Install stoobly-agent:**
```bash
uv tool install stoobly-agent --python ">=3.12,<3.16"
```

**Verify:**
```bash
stoobly-agent --help
```

Install with either pipx or uv, not both, since both put `stoobly-agent` in `~/.local/bin`.

More details: [Installation with uv](https://docs.stoobly.com/getting-started/install-and-run/installation-with-uv)

---

### Option 3: Install with Docker

**Prerequisites:**
- Docker installed ([official instructions](https://docs.docker.com/engine/install))

**Pull the image:**
```bash
docker pull stoobly/agent
```

**Verify:**
```bash
docker run \
    -v ~/.stoobly:/home/stoobly/.stoobly \
    stoobly/agent \
    stoobly-agent --help
```

More details: [Installation with Docker](https://docs.stoobly.com/getting-started/install-and-run/installation-with-docker)

---

## How do I update stoobly-agent?

### With pipx:
```bash
pipx upgrade stoobly-agent
```

### With uv:
```bash
uv tool upgrade stoobly-agent
```

### With Docker:
```bash
docker pull stoobly/agent
```

---

## What Python versions are supported?

Python 3.12, 3.13, 3.14, and 3.15 are officially supported.

If you need to install a specific Python version, use [pyenv](https://github.com/pyenv/pyenv):

```bash
pyenv install 3.13.0
pyenv local 3.13.0
export PATH="$HOME/.pyenv/bin:$PATH"
eval "$(pyenv init --path)"
eval "$(pyenv init -)"
```

---

## How do I verify stoobly-agent is installed?

### With pipx or uv:
```bash
stoobly-agent --help
```

### With Docker:
```bash
docker run \
    -v ~/.stoobly:/home/stoobly/.stoobly \
    stoobly/agent \
    stoobly-agent --help
```

---

## Next Steps

After installation:
- **API Mocking:** [How to Record Requests](https://docs.stoobly.com/guides/how-to-record-requests/)
- **E2E Testing:** [How to Integrate E2E Testing](https://docs.stoobly.com/guides/how-to-integrate-e2e-testing/)

