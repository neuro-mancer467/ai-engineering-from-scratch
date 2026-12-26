# Eric's setup notes

How to run this course on my Windows PC. Everything runs in the WSL distro named
`Ubuntu`, from the top folder of this repo.

## Start a session

1. In PowerShell, open Ubuntu in the repo folder:

   ```powershell
   wsl -d Ubuntu --cd /mnt/c/Users/ejsly/source/repos/ai-engineering-from-scratch
   ```

2. At the Ubuntu prompt, activate the Python environment. Do this in every new terminal:

   ```bash
   source .venv/bin/activate
   ```

3. Run a lesson. This is the first one:

   ```bash
   python3 phases/01-math-foundations/01-linear-algebra-intuition/code/vectors.py
   ```

## Check the setup

Run this from the repo's top folder with the environment active:

```bash
python3 phases/00-setup-and-tooling/01-dev-environment/code/verify.py --route beginner --show-later
```

## What is installed in Ubuntu

As of 2026-12-24:

| Tool | Version | Notes |
|------|---------|-------|
| Python | 3.12.16 | In `.venv`, created with uv |
| NumPy, Matplotlib, Jupyter, PyTorch | | In `.venv`; PyTorch can use the RTX 2070 |
| Rust (cargo) | 1.100.1 | |
| Julia | 1.13.5 | |
| fnm | 1.39.0 | In `~/.local/share/fnm` |
| Node.js | 22.24.0 | Installed with fnm, set as the default |

## Still to install: pnpm

Needed for the TypeScript lessons. At the Ubuntu prompt:

```bash
npm install -g pnpm
```

## Reinstall fnm and Node 22

Only needed on a new machine or a new Ubuntu. At the Ubuntu prompt:

```bash
sudo apt update && sudo apt install -y unzip
curl -fsSL https://fnm.vercel.app/install | bash
```

Close and reopen Ubuntu, then run:

```bash
fnm install 22
fnm default 22
node --version
```

## Good to know

- **Two Ubuntus:** this PC also has `Ubuntu-24.04`. The setup is only in `Ubuntu`.
  `.venv` does not work from the other one or from PowerShell.
- **Where to run commands:** tool installers work from any folder. `uv venv`,
  `uv pip install`, and `python3 phases/...` must run from the repo's top folder.
- **Git is slow in WSL** because the repo is on the Windows drive. Run Git commands
  from PowerShell instead.
- **Old Node:** v18 is still at `/usr/bin/node`. Node 22 takes priority in new terminals.
- **Undo the fnm shell change:** the original `~/.bashrc` is saved as `~/.bashrc.before-fnm`.
