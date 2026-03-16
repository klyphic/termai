# termai

> **Natural language → Bash commands, anywhere.**
> by [Klyphic](https://github.com/klyphic)

```
╔═════════════════════════════════════╗
║   ░▒▓  termai  ▓▒░   by Klyphic    ║
╚═════════════════════════════════════╝
```

`termai` is a CLI tool that converts plain English into bash commands using AI — powered by NVIDIA NIM's LLaMA 3.3 70B. Built for Linux and Android Termux (non-root).

If a command fails, termai automatically analyzes the error, generates a fix, and asks your permission to retry — up to 5 attempts. No manually copy-pasting errors.

---

## Features

- 🧠 **Natural language input** — describe what you want, get the command
- 🔁 **Agentic self-healing** — error aaya? AI khud fix dhundta hai, permission lekar retry karta hai (up to 5 attempts)
- 💬 **Explain mode** — understand every flag and part of the generated command
- ⚡ **Auto-run mode** — skip the prompt and execute directly, fixes bhi auto-apply
- 🛡️ **Danger detection** — warns before running destructive commands
- 📜 **History tracking** — every query and command saved locally
- 🔑 **Flexible API key setup** — env variable or config file, both supported
- 📦 **Zero dependencies** beyond `requests` — lightweight and fast

---

## Installation

### Termux (Android)

```bash
# 1. Install dependency
pip install requests

# 2. Download termai
curl -O https://raw.githubusercontent.com/klyphic/termai/main/termai

# 3. Install globally
cp termai $PREFIX/bin/termai
chmod +x $PREFIX/bin/termai
```

### Linux

```bash
# 1. Install dependency
pip install requests

# 2. Download termai
curl -O https://raw.githubusercontent.com/klyphic/termai/main/termai

# 3. Install globally
chmod +x termai
sudo mv termai /usr/local/bin/termai
```

---

## Setup

Get a free API key from [NVIDIA NIM](https://build.nvidia.com), then either:

**Option A — Environment variable (recommended):**
```bash
echo 'export NVIDIA_NIM_API_KEY=your_key_here' >> ~/.bashrc
source ~/.bashrc
```

**Option B — First run setup:**
```bash
termai "anything"
# termai will prompt you to enter the key and save it to ~/.termai_config
```

---

## Usage

```bash
termai "<task in plain English>"
```

### Flags

| Flag | Short | Description |
|------|-------|-------------|
| `--explain` | `-e` | Explain the generated command before running |
| `--run` | `-r` | Auto-run + auto-apply fixes without confirmation |
| `--history` | `-H` | Show past commands and queries |
| `--config` | `-c` | Reconfigure or update API key |
| `--version` | `-v` | Show version info |

---

## Agentic Self-Healing

When a command fails, termai enters a fix loop automatically:

```
termai "run app.py"
  → python3 app.py          # runs
  → ModuleNotFoundError ✗   # error detected
  → AI analyzes error output
  → ⚡ AI fix: pip3 install flask && python3 app.py
  → [2/5] AI found a fix. Run it? [y/N]: y
  → runs fix → success ✓
```

- Up to **5 attempts** per command
- Each fix gets your explicit permission before running
- Dangerous fixes (like `rm -rf`) always require manual confirm even with `--run`
- If AI suggests the same command twice, loop stops automatically

---

## Examples

```bash
# Basic usage
termai "list all files sorted by size"
termai "show disk usage of current folder"
termai "find all .log files older than 7 days"

# Explain mode — understand the command
termai "compress this folder into a tar.gz" --explain

# Auto-run — no confirmation prompt
termai "count lines in all .py files" --run

# View history
termai --history
```

### Example Output

```
  ╔═════════════════════════════════════╗
  ║   ░▒▓  termai  ▓▒░   by Klyphic    ║
  ╚═════════════════════════════════════╝
  Natural language → Bash · LLaMA 3.3 70B

  cwd: /home/user/projects
  ?   compress this folder into a tar.gz

  $ tar -czf projects.tar.gz .

  Run? [y/N]: y

  ── output ──────────────────────────────
  exit 0
```

---

## Data & Privacy

- History is stored locally at `~/.termai_history.json` (last 200 entries)
- API key (if saved) is stored at `~/.termai_config` with `600` permissions
- No data is sent anywhere except NVIDIA NIM's API for command generation

---

## Requirements

- Python 3.7+
- `requests` library
- NVIDIA NIM API key (free tier available)

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">
  <sub>Built with ⚡ by <strong>Klyphic</strong> · v1.1.0</sub>
</div>
