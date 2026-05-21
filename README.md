# OpenCode + NVIDIA: Setup Guide

Install [OpenCode](https://opencode.ai), an open-source AI coding agent, and connect it to NVIDIA's free API for coding models.

---

## 1. Install OpenCode

### macOS

```bash
# Homebrew (recommended)
brew install anomalyco/tap/opencode

# Or via curl
curl -fsSL https://opencode.ai/install | bash

# Or via npm
npm install -g opencode-ai
```

### Linux

```bash
# curl (any distro)
curl -fsSL https://opencode.ai/install | bash

# Homebrew
brew install anomalyco/tap/opencode

# Arch Linux
sudo pacman -S opencode
# or latest from AUR
paru -S opencode-bin

# npm
npm install -g opencode-ai
```

### Windows

**Recommended:** Use [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) for best performance, then follow the Linux steps above.

```powershell
# Chocolatey
choco install opencode

# Scoop
scoop install opencode

# npm
npm install -g opencode-ai

# Docker (any OS)
docker run -it --rm ghcr.io/anomalyco/opencode
```

---

## 2. Get a Free NVIDIA API Key

1. Go to **[build.nvidia.com](https://build.nvidia.com)** and sign up for a free NVIDIA Developer account.
2. Find any model on the catalog (e.g., Nemotron, Llama, DeepSeek) and click **Get API Key**.
3. You may need to verify your phone number.
4. Copy your API key (starts with `nvapi-`).

NVIDIA provides **free API credits** for many open models including Nemotron, Llama, Qwen, and DeepSeek variants.

---

## 3. Connect OpenCode to NVIDIA

### Option A: Using the TUI (easiest)

Run opencode in your project directory:

```bash
opencode
```

Then use the `/connect` command inside the TUI:

```
/connect
```

- Search for **NVIDIA**
- Paste your `nvapi-...` key when prompted
- Press Enter

### Option B: Using the CLI

```bash
opencode auth login
```

- Select **NVIDIA**
- Paste your API key

### Option C: Environment variable

```bash
export NVIDIA_API_KEY=nvapi-your-key-here
opencode
```

---

## 4. Select a Model and Variant

### `/model` command

Inside the TUI, run:

```
/model
```

This shows all available NVIDIA models. Select one like:

- `nvidia/nemotron-3-super-120b-a12b`
- `nvidia/deepseek-ai/deepseek-v3.1`
- `nvidia/meta/llama-3.3-70b-instruct`

### Model variants

Many models support **variants** (reasoning effort levels). After selecting a model, you can choose:

| Variant | Description |
|---------|-------------|
| `none` | No reasoning (fastest, cheapest) |
| `low` | Minimal reasoning |
| `medium` | Balanced reasoning (good default) |
| `high` | High reasoning effort (best for complex tasks) |

Switch variants without changing models using the variant cycle keybind.

### Check available models

```bash
opencode models
```

---

## 5. Verify Setup

Run opencode and start a conversation:

```bash
opencode
```

You should see your NVIDIA models listed. Ask something simple to confirm it's working:

```
Hello, what model are you running?
```

---

## 6. Advanced: Custom Configuration

For more control, add an `opencode.json` in your project root:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "nvidia": {
      "options": {
        "baseURL": "https://integrate.api.nvidia.com/v1"
      },
      "models": {
        "deepseek-ai/deepseek-v3.1": {
          "name": "DeepSeek V3.1"
        },
        "nvidia/nemotron-3-super-120b-a12b": {
          "name": "Nemotron 3 Super"
        }
      }
    }
  }
}
```

### On-prem / NIM

If running NVIDIA NIM locally:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "nvidia": {
      "options": {
        "baseURL": "http://localhost:8000/v1"
      }
    }
  }
}
```

---

## Tips

- Credentials are stored in `~/.local/share/opencode/auth.json`
- Use `/init` inside a project to have OpenCode analyze your repo and generate an `AGENTS.md`
- Use `/undo` to revert changes, `/redo` to reapply
- NVIDIA's free tier is generous — monitor usage at [build.nvidia.com](https://build.nvidia.com)

---

## Resources

- [OpenCode Docs](https://opencode.ai/docs)
- [OpenCode GitHub](https://github.com/anomalyco/opencode)
- [NVIDIA Build](https://build.nvidia.com)
- [NVIDIA API Key Setup](https://org.ngc.nvidia.com/setup/api-key)
