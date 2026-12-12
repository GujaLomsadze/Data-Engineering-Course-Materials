# Windows setup: from fresh Windows to a working course environment

Start: a fresh Windows 10 (2004+) or Windows 11 PC with PowerShell.
End: Ubuntu in WSL2, zsh, Docker, Python, Claude Code with a status line, and the course repo cloned.

Time: about 60–90 minutes, mostly downloads. Do it in order; each part ends with a **Check**.

Two terminals are used below. The heading of each block says which one:

- **PowerShell (Admin)**: Start menu → type `PowerShell` → right-click → *Run as administrator*
- **Ubuntu**: Windows Terminal → the dropdown next to the tab → *Ubuntu*

Copy-paste each block whole.

---

## 1. Install WSL2 and Ubuntu

**PowerShell (Admin)**

```powershell
wsl --install -d Ubuntu-24.04
```

Restart Windows when it asks. After the restart an Ubuntu window opens and asks for a
**username and password**. Pick short ones; you will type the password for `sudo`.

If the window does not open: Start menu → *Ubuntu 24.04*.

**PowerShell** (normal is fine)

```powershell
wsl --update
wsl -l -v
```

**Check:** `wsl -l -v` shows `Ubuntu-24.04` with `VERSION 2`.

Error about virtualization? See [Troubleshooting](#troubleshooting), item 1.

## 2. Windows tools

**PowerShell (Admin)**

```powershell
winget install -e --id Microsoft.WindowsTerminal
winget install -e --id Microsoft.VisualStudioCode
winget install -e --id Docker.DockerDesktop
```

Windows 11 already has Windows Terminal; winget then says "already installed". That is fine.

Restart Windows once more (Docker Desktop needs it).

## 3. WSL settings

**PowerShell**

```powershell
notepad $env:USERPROFILE\.wslconfig
```

Say *Yes* to create the file, paste this, save:

```ini
[wsl2]
memory=10GB
# Windows 11 only: share the network with Windows (VPNs and localhost just work)
networkingMode=mirrored
dnsTunneling=true
```

On a 16 GB machine `memory=10GB` leaves Windows enough room. On Windows 10 delete the
last two lines.

Then restart WSL:

```powershell
wsl --shutdown
```

**Ubuntu**: turn on systemd (lets services run normally inside WSL)

```bash
sudo tee /etc/wsl.conf > /dev/null <<'EOF'
[boot]
systemd=true
EOF
```

Close Ubuntu, run `wsl --shutdown` in PowerShell, open Ubuntu again.

**Check (Ubuntu):** `ps -p 1 -o comm=` prints `systemd`.

## 4. Base packages

**Ubuntu**

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl unzip jq build-essential zsh
```

**Check:** `git --version` and `zsh --version` print versions.

## 5. Git and GitHub

**Ubuntu**: use your own name and the email of your GitHub account

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.autocrlf input
ssh-keygen -t ed25519 -C "you@example.com" -N "" -f ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
```

Copy the printed line (starts with `ssh-ed25519`). On GitHub: *Settings → SSH and GPG keys →
New SSH key* → paste → save.

**Check:** `ssh -T git@github.com` answers `Hi <your-username>! You've successfully authenticated`.
Type `yes` if it asks about the host fingerprint.

## 6. Docker

1. Start **Docker Desktop** from the Start menu, accept the terms, skip sign-in.
2. *Settings → Resources → WSL integration* → turn on **Ubuntu-24.04** → *Apply & restart*.
3. Close and reopen the Ubuntu terminal.

**Check (Ubuntu):**

```bash
docker compose version
docker run --rm hello-world
```

`hello-world` prints `Hello from Docker!`.

> **Can't use Docker Desktop?** It needs a paid license at companies over 250 employees or
> $10M revenue. Instead, install Docker Engine inside Ubuntu (skip steps 1–3 above):
>
> ```bash
> curl -fsSL https://get.docker.com | sh
> sudo usermod -aG docker $USER
> ```
>
> Then `wsl --shutdown` in PowerShell, reopen Ubuntu, and run the check.

## 7. zsh and oh-my-zsh

A nicer shell: history search, suggestions as you type, git info in the prompt.

**Ubuntu**

```bash
chsh -s "$(which zsh)"
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" "" --unattended
git clone https://github.com/zsh-users/zsh-autosuggestions ~/.oh-my-zsh/custom/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting ~/.oh-my-zsh/custom/plugins/zsh-syntax-highlighting
sed -i 's/^plugins=(git)$/plugins=(git z zsh-autosuggestions zsh-syntax-highlighting)/' ~/.zshrc
```

Plugins: `git` (git aliases), `z` (jump to folders you visited: `z course`),
autosuggestions (grey suggestion from history, press → to accept), syntax-highlighting
(a red command means a typo).

Now add the course starter block to the end of `~/.zshrc`:

```bash
cat >> ~/.zshrc <<'EOF'

# --- course starter ---
export PATH="$HOME/.local/bin:$PATH"

# navigation
alias ..='cd ..'
alias ...='cd ../..'
mkcd() { mkdir -p "$1" && cd "$1" }

# files
alias ll='ls -lah'
alias lt='ls -lath'         # newest first

# git
alias s='git status'
alias glog='git log --oneline --graph --decorate'
alias gundo='git reset --soft HEAD~1'   # undo last commit, keep the changes

# docker
alias dps='docker ps'
alias dlog='docker logs -f'
alias dupd='docker compose up -d'
alias ddown='docker compose down'

# shell
alias reload='source ~/.zshrc'
alias copy='clip.exe'       # pipe into the Windows clipboard: cat file | copy
alias open='explorer.exe'   # open . shows the current folder in Explorer
EOF
```

Close Ubuntu and open it again.

**Check:** `echo $SHELL` ends in `/zsh`, and typing `gi` shows a grey suggestion.

**Optional, nicer prompt (powerlevel10k):** needs a special font.
1. Download and install the 4 *MesloLGS NF* fonts from
   https://github.com/romkatv/powerlevel10k#manual-font-installation (double-click → Install).
2. Windows Terminal → *Settings → Ubuntu → Appearance → Font face* → `MesloLGS NF`.
3. Ubuntu:
   ```bash
   git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ~/.oh-my-zsh/custom/themes/powerlevel10k
   sed -i 's|^ZSH_THEME=.*|ZSH_THEME="powerlevel10k/powerlevel10k"|' ~/.zshrc
   exec zsh
   ```
   A wizard starts; answer its questions. Rerun later with `p10k configure`.

## 8. Python (uv) and Node

**Ubuntu**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
exec zsh
uv python install 3.12
nvm install --lts
```

uv manages Python versions and project environments. Node is only needed for small tools
(the status line below, slide rendering).

**Check:** `python3 --version` (3.12+), `uv --version`, `node --version` all print versions.

## 9. Claude Code

**Ubuntu**

```bash
curl -fsSL https://claude.ai/install.sh | bash
exec zsh
claude --version
claude
```

On first start Claude Code asks you to log in. If no browser opens, copy the printed link into
your Windows browser, log in, and paste the code back. Type `/exit` to leave.

You need a paid Claude plan (Pro or higher) or API access.

## 10. Status line

The status line is the bar at the bottom of Claude Code. Ours shows the model, git branch,
how full the context window is, and how much of your usage limit is left. That is your
cost and context meter for the whole course.

**Ubuntu**

```bash
npx -y ccstatusline@latest
```

A menu opens. A good start:

- Line 1: *Model*, *Git Branch*, *Git Changes*
- Line 2: *Context Bar*, *Session Usage*, *Reset Timer*

Then choose **Install to Claude Code** and quit.

**Check:** start `claude`; the bar shows at the bottom after your first message.

Under the hood, Claude Code pipes a JSON object (model, folder, context, limits) into the
status line command and prints whatever it returns. In class we will also let Claude write
one from scratch with `/statusline`.

## 11. Clone the course repo

**Keep all code inside Ubuntu's home folder (`~`), never under `/mnt/c` or `/mnt/d`.**
Files on the Windows drive are slow from WSL (10× or worse) and break file watching and
some builds.

1. On GitHub, fork `GujaLomsadze/Data-Engineering-Course-Materials`.
2. **Ubuntu** (replace `<your-username>`):

```bash
mkdir -p ~/code && cd ~/code
git clone git@github.com:<your-username>/Data-Engineering-Course-Materials.git
cd Data-Engineering-Course-Materials
code .
```

`code .` opens VS Code on Windows, connected to WSL (it installs the WSL extension the first
time). The bottom-left corner shows `WSL: Ubuntu-24.04`.

You can reach these files from Windows Explorer too: type `\\wsl$\Ubuntu-24.04\home` in the
address bar, or run `open .` in Ubuntu.

## Final check

**Ubuntu**, inside the course repo:

```bash
git --version
docker compose version
python3 --version
claude --version
pwd                          # must start with /home/, not /mnt/
ps -p 1 -o comm=             # systemd
docker run --rm hello-world  # Hello from Docker!
```

All print something sensible? You are ready for lecture 2.

---

## Troubleshooting

1. **`wsl --install` fails: "virtualization is not enabled" / error 0x80370102**
   Task Manager → Performance → CPU → *Virtualization* must say *Enabled*. If not, enable it in
   the BIOS (Intel: *VT-x*, AMD: *SVM*), then run the install again.

2. **`docker: command not found` in Ubuntu**
   Docker Desktop is not running, or WSL integration is off: *Settings → Resources → WSL
   integration → Ubuntu-24.04* on. Reopen the terminal.

3. **`permission denied ... /var/run/docker.sock`** (Docker Engine path)
   `sudo usermod -aG docker $USER`, then `wsl --shutdown` in PowerShell and reopen Ubuntu.

4. **Everything is slow: git, pytest, installs**
   Run `pwd`. If it starts with `/mnt/`, the repo is on the Windows drive. Clone it again into
   `~/code` (step 11).

5. **No internet inside Ubuntu (often on a company VPN)**
   Windows 11: check `networkingMode=mirrored` and `dnsTunneling=true` in `.wslconfig` (step 3),
   then `wsl --shutdown`. Test with `curl -I https://github.com`.

6. **Windows gets slow while Docker runs / `vmmem` uses all RAM**
   Lower `memory=` in `.wslconfig`, then `wsl --shutdown`. Stop stacks you don't use:
   `docker compose down`.

7. **Claude Code login: browser doesn't open**
   Copy the link from the terminal into your Windows browser, then paste the code back.

Still stuck: bring the exact error message (copy it, no screenshots) to lecture 2.
