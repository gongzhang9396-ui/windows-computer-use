# Contributing to Windows Computer Use

Thanks for your interest in contributing to **windows-computer-use**! Pull requests, bug reports, compatibility fixes for tricky Windows apps (Qt5, Electron, WPF, Direct3D/GPU canvases), and test improvements are all very welcome.

> **中文贡献说明**：欢迎任何形式的 PR、Bug 反馈和软件兼容改进！请直接 **Fork 本仓库 → 新建分支 → 跑通本地单测 → 提交 Pull Request 到 `main`**。PR 提交后会自动触发 GitHub Actions 的 Windows 单元测试和 Linux MCP Schema 检查。

---

## Quick Start (Local Development)

Requires **Windows 10/11** and **Python 3.11+**.

```powershell
# 1. Fork the repo on GitHub, then clone your fork
git clone https://github.com/<your-username>/windows-computer-use.git
cd windows-computer-use

# 2. Create a virtual environment and install in editable mode (with demo extras for DOCX tests)
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e ".[demo]"

# 3. Run the unit test suite
python -m unittest discover -s tests -v
```

Using [`uv`](https://docs.astral.sh/uv/) works too:

```powershell
uv venv
uv pip install -e ".[demo]"
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

---

## Pull Request Workflow

1. **Create a focused branch** from the latest `main`:
   ```powershell
   git checkout -b fix/short-description
   ```
2. **Keep changes scoped**: one bug fix or feature per PR makes review fast and clean.
3. **Add or update unit tests** in `tests/test_core.py` for behavioral changes or regressions.
4. **Run all tests locally** before opening the PR:
   ```powershell
   python -m unittest discover -s tests -v
   ```
5. **Open a Pull Request** targeting `main` and fill out the PR template. Maintainers typically merge via **Squash and merge** once CI checks pass.

---

## Project Guardrails

Please keep these core invariants intact:

- **MCP Surface Stability**: The server intentionally exposes a compact set of 16 tools (enforced by `test_mcp_server_registers_all_sixteen_v3_tools`). If you want to add or rename an MCP tool, please open a Feature Request issue first to align on design.
- **No UIPI / Security Bypass**: Elevated/Administrator windows must surface `ADMIN_UIPI_BLOCKED` cleanly. Do not add code that bypasses UAC, UIPI, or OS permission boundaries.
- **Linux Import Compatibility**: Keep `win_cu.mcp_server` importable on non-Windows platforms (via `sys.platform == "win32"` guards) so MCP directories such as Glama can inspect tool schemas inside Linux containers.
- **Zero Secrets or Personal Data**: Never commit API keys, personal screenshots containing private chats/credentials, or hardcoded local paths.
- **Pure-Python / Lightweight Defaults**: Avoid adding heavy mandatory runtime dependencies (e.g., OpenCV, PyTorch, or multi-GB OCR models). Optional accelerators should remain strictly optional with clean fallbacks.

---

## Reporting Bugs

When filing a bug report for a specific desktop app, sharing these details helps us fix it quickly:
- Windows version (e.g., Windows 11 24H2) & display scaling (e.g., 125% / 150%)
- Target app name, process name, and Win32 window class (from `desktop_windows`)
- Whether the target app runs elevated (`[ADMIN]` / `[ADMIN_UIPI_BLOCKED]`)
- Minimal steps to reproduce and any error traceback
