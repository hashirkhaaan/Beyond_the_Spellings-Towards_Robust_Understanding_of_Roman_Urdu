# Phase 0 — Local Environment Audit

**Observed:** 5 December 2026, from the Windows machine running this repository.  
**Scope:** Environment and repository metadata only. Dataset files were not opened or inspected.

## Observed environment

| Item | Observed finding |
|---|---|
| Operating system | Microsoft Windows 11 Pro, 64-bit; version `10.0.26300`, build `26300`. |
| Python launcher / global command | `py` and `python` did not resolve on `PATH`. |
| Existing virtual environment | `.venv` exists; its `pyvenv.cfg` identifies CPython `3.13.7`, with `include-system-site-packages = false`. |
| Python in existing environment | `Python 3.13.7`. |
| pip in existing environment | `pip 26.3` at `.venv\Lib\site-packages\pip` (Python 3.13). |
| CPU | AMD Ryzen 5 3500U with Radeon Vega Mobile Gfx; 4 cores, 8 logical processors; reported max clock 2100 MHz. |
| Installed RAM | 13.92 GiB as reported from Windows physical-memory bytes. |
| Available disk | C: 14.35 GiB free; D: 47.68 GiB free at inspection. The repository is on C:. |
| JupyterLab / Notebook / ipykernel | `jupyter` and `jupyter-lab` are not on `PATH`; `jupyterlab`, `notebook`, and `ipykernel` are not installed in the existing `.venv`. |
| Git | `git version 2.53.0.windows.1`; branch `main`, tracking `origin/main`. Initial status: `## main...origin/main` and `?? main.py`; tracked `git diff --stat` was empty. |
| Repository setup | Existing `.venv`; no root dependency manifest was present at inspection. |

The repository listing showed three candidate CSV filenames in `data/raw/`, but only names were seen. Their contents, provenance, source version, checksums, schemas and suitability have not been verified. This is not a dataset audit.

## Commands used and findings

Commands were run from the repository root in PowerShell:

| Command | Purpose / observed result |
|---|---|
| `Get-CimInstance Win32_OperatingSystem \| Select-Object Caption,Version,BuildNumber,OSArchitecture,LastBootUpTime` | OS identity: Windows 11 Pro, version 10.0.26300, build 26300, 64-bit. |
| `Get-CimInstance Win32_Processor \| Select-Object Name,NumberOfCores,NumberOfLogicalProcessors,MaxClockSpeed` | CPU model, 4 cores and 8 logical processors. |
| `Get-CimInstance Win32_ComputerSystem \| Select-Object @{Name='InstalledRAM_GiB';Expression={[math]::Round($_.TotalPhysicalMemory / 1GB,2)}}` | 13.92 GiB installed RAM. |
| `Get-PSDrive -PSProvider FileSystem \| Select-Object Name,Root,@{Name='Free_GiB';Expression={[math]::Round($_.Free / 1GB,2)}}` | C: 14.35 GiB free; D: 47.68 GiB free. |
| `Get-Command py,python,jupyter,jupyter-lab -ErrorAction SilentlyContinue` (checked individually in the guarded follow-up) | None of these commands resolved on `PATH`. |
| `py --version` | Attempted; PowerShell reported that `py` was not recognized. This was an environment finding, not a Python execution. |
| `.\.venv\Scripts\python.exe --version` | `Python 3.13.7`. |
| `.\.venv\Scripts\python.exe -m pip --version` | `pip 26.3 ... (python 3.13)`. |
| `.\.venv\Scripts\python.exe -m pip show jupyterlab` (also checked `notebook` and `ipykernel`) | Each was not installed in the existing environment. |
| `.\.venv\Scripts\python.exe -m pip install --dry-run --ignore-installed -r requirements.txt` | Dependency resolution succeeded for this Python 3.13 environment without installing packages. The resolver selected NumPy 2.5.5, pandas 3.1.2, scikit-learn 1.9.1, matplotlib 3.11.2, openpyxl 3.1.5, JupyterLab 4.6.7, ipykernel 7.4.0 and ipywidgets 8.1.9. |
| `git --version` | `git version 2.53.0.windows.1`. |
| `git status --short --branch` | Branch `main`; existing untracked `main.py`. |
| `git diff --stat` | No tracked changes at initial inspection. |
| `Get-ChildItem -Force -Recurse -Depth 3 ...` | Repository structure and filenames only; no dataset content opened. |

One initial combined probe stopped after the missing `py` command returned an error; a guarded follow-up completed the remaining checks. No system Python was modified and no package was installed.

## Setup on this machine

The existing `.venv` must be reused, not deleted or replaced.

### PowerShell

From the repository root:

```powershell
.\.venv\Scripts\Activate.ps1
python --version
python -m pip --version
python -m pip install -r requirements.txt
jupyter lab
```

### Command Prompt alternative

```bat
.venv\Scripts\activate.bat
python --version
python -m pip install -r requirements.txt
jupyter lab
```

The first PowerShell activation is process-local. If script activation is blocked by local policy, use the Command Prompt alternative rather than changing the machine-wide execution policy. The project dependency file includes JupyterLab, its kernel package, and the planned notebook widget dependency; after installing it, launch with `jupyter lab`.

## Environment-specific issues and cautions

- The existing virtual environment uses Python 3.13.7, which exceeds the project's documented Python 3.10 minimum. A pip dry-run resolved all eight direct requirements for this interpreter without installation. This confirms resolver compatibility for this environment; clean-kernel notebook execution remains to be tested later.
- Since `py` and global `python` are unavailable on `PATH`, use the existing virtual environment activation commands above. Do not attempt to replace `.venv`.
- Jupyter is not yet available. Install project dependencies only inside `.venv`; no global installation is needed.
- C: has limited free space relative to the datasets/models that may later be downloaded/generated. Keep raw/processed data and model artifacts out of Git and monitor available space. D: has more free space, but moving project data there would require a separately documented path decision.
- No dependencies were installed and no dataset was downloaded, opened, parsed, or transformed during this audit.
- `main.py` was an empty, untracked file at initial inspection but was absent from the final status check. No command in this audit edited or removed it, and it was not restored; check whether its disappearance was intentional.
