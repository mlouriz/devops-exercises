# Speed Up Git Bash on Windows

These fixes are ordered from biggest to smallest impact.

## 1. Exclude Git folders from Windows Defender

Real-time scanning is usually the main cause. Add exclusions for:

- `C:\Program Files\Git`
- Your repositories folder (e.g. `C:\repos`)

To add them, open **Windows Security → Virus & threat protection → Manage settings → Exclusions**.

## 2. Enable Git's built-in caches

These help most on large repos:

```bash
git config --global core.fscache true
git config --global core.preloadindex true
git config --global core.fsmonitor true
git config --global core.untrackedcache true
git config --global feature.manyFiles true
```

## 3. Simplify the prompt

The default PS1 runs `__git_ps1` every time you press Enter. Replace it in `~/.bashrc`:

```bash
export PS1='\[\e[32m\]\u \[\e[33m\]\w\[\e[0m\] $ '
```

Or edit `/etc/profile.d/git-prompt.sh` and remove the `__git_ps1` call.

## 4. Clean up `.bashrc` / `.bash_profile`

Remove heavy init lines like `nvm`, `conda init` and `pyenv`, or load them lazily. To measure startup time:

```bash
time bash -i -c exit
```

## 5. Fix slow startup on corporate / AD domain machines

This stops Bash from querying the domain controller every time it starts:

```bash
mkpasswd -l -c > /etc/passwd
mkgroup -l -c > /etc/group
```

Then set this in `/etc/nsswitch.conf`:

```
db_home: env
```

## 6. Keep things up to date and local

- Update Git for Windows to the latest version.
- Keep repos on a local SSD, not a network drive or a OneDrive-synced folder.

## 7. Consider WSL2

For heavy DevOps work (Ansible, kubectl, large repos), WSL2 is much faster than Git Bash. Keep your repos inside the Linux filesystem (`~/`), not under `/mnt/c`.

## Quick triage

| Symptom | Start with |
|---|---|
| Slow to open the terminal | #1, #4, #5 |
| Slow `git status` / git commands | #1, #2 |
| Lag after every Enter | #3 |
