# Local Qwen 4 + Claude Code Setup Guide (Windows)

Run **Qwen 4 35B-A3B** locally off an external SSD with `llama.cpp` and wire it directly into **Claude Code** on Windows — no Claude Pro subscription required.

This guide is ready to paste directly into Notion or save as a GitHub `README.md`.

## What You’ll Need

- **OS:** Windows 11 (tested on Windows 11 Pro)
- **Hardware used in the video:** NVIDIA RTX 5070 Ti (16GB VRAM), AMD Ryzen 9 9950X, 64GB DDR5 RAM
- **External SSD:** Samsung Portable SSD T9 (mounted at `E:\`, storing the model in `E:\models`)
- **Runtime:** `llama.cpp` Windows CUDA build (`llama-server.exe`), placed in `D:\llama-cpp`
- **Model:** `Qwen4-35B-A3B` (`UD-IQ4_XS`, 2-part split GGUF)
- **CLI:** Claude Code installed and runnable from PowerShell (`claude`)

## Recommended Folder Layout

```text
D:\llama-cpp\
  llama-server.exe
  start-qwen.bat

E:\models\UD-IQ4_XS\
  Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
  Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf

D:\claude\
  (your project folder)
```

> If your SSD uses a different drive letter than `E:\`, or your `llama.cpp` folder is somewhere other than `D:\llama-cpp`, update those two paths in Step 1 below.

## Step 1: Create `start-qwen.bat`

Create a file named `start-qwen.bat` inside `D:\llama-cpp\` and paste this in:

```bat
@echo off
cd /d D:\llama-cpp
llama-server.exe ^
  -m "E:\models\UD-IQ4_XS\Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf" ^
  -ngl 99 ^
  --load-mode mmap ^
  --lazy-mode on ^
  -ot per_layer_token_embd=CPU ^
  --ctx-size 131072 ^
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0 ^
  --host 127.0.0.1 --port 8080
pause
```

### What each important flag does

| Flag | Purpose |
| :--- | :--- |
| `-m "..."` | Points to the first shard (`00001-of-00002`) of your split GGUF model on the Samsung T9 (`E:\models`). `llama.cpp` automatically finds the second shard. |
| `-ngl 99` | Offloads layers to your GPU. Adjust lower if you have less VRAM than 16GB. |
| `--load-mode mmap` | Memory-maps the model file directly from disk. |
| `--lazy-mode on` | Loads tensors on demand rather than pulling everything up front. |
| `-ot per_layer_token_embd=CPU` | Keeps per-layer token embeddings on CPU to leave more VRAM free for layers and context. |
| `--ctx-size 131072` | Sets a 131K token context window (needed for Claude Code’s large system prompt + tool definitions). |
| `--temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0` | Sampling defaults tuned for Qwen 4. |
| `--host 127.0.0.1 --port 8080` | Exposes the server locally on `http://localhost:8080`. |

## Step 2: Start the Local Server

Double-click `start-qwen.bat`.

Wait until the terminal finishes loading and shows the server slots ready on `127.0.0.1:8080`. Keep this terminal window open while using Claude Code.

## Step 3: Connect Claude Code (PowerShell)

Open PowerShell inside your project folder (e.g., `D:\claude`) and run:

```powershell
$env:ANTHROPIC_BASE_URL="http://localhost:8080"
$env:ANTHROPIC_AUTH_TOKEN="local"
$env:ANTHROPIC_API_KEY=""
$env:CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC="1"
claude
```

### What each variable does

- `ANTHROPIC_BASE_URL`: Redirects Claude Code from Anthropic’s API to your local `llama-server.exe`.
- `ANTHROPIC_AUTH_TOKEN`: Dummy token so Claude Code doesn’t ask you to log in.
- `ANTHROPIC_API_KEY`: Cleared so it won’t accidentally fall back to a paid API key.
- `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`: Disables background telemetry/update calls.

## 3 Real Quirks You’ll Hit (Nothing Is Broken)

### 1. Wrong Model Label & Slow First Prompt
- Claude Code will display **`Switched to Opus 5.5`** — ignore it. It has no idea Qwen 4 is running behind `localhost:8080`.
- Your **very first prompt will be slow** (in the video run: **1m 39s**) because Claude Code sends its entire system prompt and tool definitions up front. Once that prefix is cached, follow-up replies are much faster.

### 2. `400 reasoning_effort "medium"` Fallback Chain
- You may see a `400` error saying `reasoning_effort "medium" is not supported by the chat template` (supported levels: `low`, `high`, `xhigh`).
- You don’t need to intervene: Claude Code silently falls back across `Opus 5.6 → Opus 5.5 → Opus 5` and continues generating normally.

### 3. Auto Mode Approval Prompts
- Claude Code’s Auto mode tries to run a server-side safety check against Anthropic’s servers, which fails over `localhost:8080`.
- As a result, it prompts you to **manually approve (`Yes` / `Enter`)** before executing Bash/shell commands (like installing `pytest` or running `node -e`). Read the command, approve it, and keep going.

## Test Prompts Used in the Video

### Demo 1: Autonomous Self-Healing Coding Loop (`D:\claude\demo_app`)

```text
Create calc.py (add, subtract, multiply, divide with ValueError on divide-by-zero) and test_calc.py (using pytest). Intentionally plant one subtle bug in calc.py, run pytest to see it fail, fix the bug, and re-run pytest until all tests pass.
```

**Expected result (from video):**
- Plants an off-by-one bug in `subtract` (`a - b + 1`).
- Run 1 installs `pytest` (if missing) and fails: `FAILED test_calc.py::test_subtract - assert 3 == 2` (`1 failed, 4 passed`).
- Fixes `subtract` back to `a - b`.
- Run 2 passes: `5 passed` (total time in video: **2m 2s**).

### Demo 2: Single-File Interactive Web App (`D:\claude\live_dashboard\index.html`)

```text
Build a sleek dark-mode Local AI Token & VRAM Cost Calculator as a single-file HTML + CSS + JS app (zero external libraries). Include inputs for Model size (B params), Quantization (Q4/Q8/FP16), Monthly tokens (M), and Cloud API price per 1M tokens ($). Show live outputs for VRAM needed (GB), monthly cloud cost saved ($), break-even days on a $2,000 PC, and an animated 1-year Cloud vs. Local bar chart.
```

**Math catch to double-check:**
In the recorded run, the generated calculator amortized the `$2,000` PC over 36 months (`~$55.56/mo`) plus power (`~$12.60/mo`) for a `$68.16/mo` local cost, and *then* divided the full `$2,000` PC price by the savings left over — double-counting the PC. Using electricity only as the recurring local cost, the default break-even is **~209 days** instead of **259 days**. Always verify generated financial/amortization formulas before trusting the output.

## Quick Troubleshooting

- **Claude Code won’t connect:** Confirm `start-qwen.bat` is still open and listening on `http://127.0.0.1:8080`, and that all four `$env:` variables were set in the *same* PowerShell window where you ran `claude`.
- **Model not found error:** Check line 4 of `start-qwen.bat`. Make sure the drive letter matches your T9 SSD and both `-00001-of-00002.gguf` and `-00002-of-00002.gguf` sit in the same folder.
- **Out of VRAM / crashes on load:** Reduce `-ngl` or `--ctx-size` slightly, and confirm `-ot per_layer_token_embd=CPU` is present.
- **PowerShell `&&` error:** On Windows PowerShell 5.1, use `;` instead of `&&` when chaining commands manually.
