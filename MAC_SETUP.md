# Mac setup: from a fresh Mac to a working course environment

Start: a Mac with macOS 13 (Ventura) or newer, Apple Silicon (M1–M4) or Intel.
End: Homebrew, zsh with oh-my-zsh, Git with SSH, Python, Claude Code with a status line, and
the course repo cloned.

Docker is not part of this guide. It comes later in the course, when we need it.

Time: about 30–45 minutes, mostly downloads. Do it in order; each part ends with a **Check**.

All commands run in **Terminal**: press `Cmd + Space`, type `Terminal`, press Enter.
Copy-paste each block whole.

---

## 1. Command Line Tools

Apple's compilers and `git`. Homebrew needs them.

```bash
xcode-select --install
```

A window asks to install; click *Install* and wait (5–15 minutes). If it says the tools are
already installed, move on.

**Check:** `git --version` prints a version.

## 2. Homebrew

The package manager for macOS. Everything below installs through it.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

It asks for your Mac password (typing shows nothing; that is normal) and to press Enter.

**Apple Silicon only:** add Homebrew to your PATH. The installer prints these lines at the end
under *Next steps*; run them:

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

Not sure which chip you have? Apple menu (top-left) → *About This Mac*. "Chip: Apple M…" means Apple Silicon.

**Check:** `brew --version` prints a version.

## 3. Base tools and apps

```bash
brew install git jq wget
brew install --cask visual-studio-code
```

`git` from Homebrew is newer than Apple's. VS Code is the editor we use in class.

Optional, but nicer than Terminal: `brew install --cask iterm2`, then use iTerm instead of
Terminal from here on.

**Check:** `code --version` prints a version. If `code` is not found: open VS Code →
`Cmd + Shift + P` → *Shell Command: Install 'code' command in PATH*.

## 4. Git and GitHub

Use your own name and the email of your GitHub account:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
ssh-keygen -t ed25519 -C "you@example.com" -N "" -f ~/.ssh/id_ed25519
pbcopy < ~/.ssh/id_ed25519.pub
```

The public key is now in your clipboard. On GitHub: *Settings → SSH and GPG keys →
New SSH key* → paste → save.

**Check:** `ssh -T git@github.com` answers `Hi <your-username>! You've successfully authenticated`.
Type `yes` if it asks about the host fingerprint.

## 5. zsh and oh-my-zsh

zsh is already the default shell on macOS. oh-my-zsh makes it nicer: history search,
suggestions as you type, git info in the prompt.

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" "" --unattended
git clone https://github.com/zsh-users/zsh-autosuggestions ~/.oh-my-zsh/custom/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting ~/.oh-my-zsh/custom/plugins/zsh-syntax-highlighting
sed -i '' 's/^plugins=(git)$/plugins=(git z zsh-autosuggestions zsh-syntax-highlighting)/' ~/.zshrc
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

# shell
alias reload='source ~/.zshrc'
alias copy='pbcopy'         # pipe into the clipboard: cat file | copy
EOF
```

`open .` already works on macOS: it shows the current folder in Finder.

Close Terminal (`Cmd + Q`) and open it again.

**Check:** `echo $ZSH` prints a path ending in `.oh-my-zsh`, and typing `gi` shows a grey
suggestion.

**Optional, nicer prompt (powerlevel10k):**

```bash
brew install --cask font-meslo-lg-nerd-font
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ~/.oh-my-zsh/custom/themes/powerlevel10k
sed -i '' 's|^ZSH_THEME=.*|ZSH_THEME="powerlevel10k/powerlevel10k"|' ~/.zshrc
```

Set the font: Terminal → *Settings → Profiles → Text → Font → Change* → `MesloLGS Nerd Font`
(iTerm: *Settings → Profiles → Text → Font*). Then run `exec zsh`; a wizard starts. Rerun it
later with `p10k configure`.

## 6. Python (uv) and Node

```bash
brew install uv node
uv python install 3.12 --default
```

uv manages Python versions and project environments. Node is only needed for small tools
(the status line below, slide rendering).

macOS ships an old `python3` (3.9). `--default` puts uv's 3.12 in `~/.local/bin`, which the
starter block put first in your PATH. Run `exec zsh` after the install.

**Check:** `python3 --version` (3.12+), `uv --version`, `node --version` all print versions.

## 7. Claude Code

```bash
curl -fsSL https://claude.ai/install.sh | bash
exec zsh
claude --version
claude
```

On first start Claude Code opens your browser to log in. Type `/exit` to leave.

You need a paid Claude plan (Pro or higher) or API access.

## 8. Status line

The status line is the bar at the bottom of Claude Code. Ours shows the model, git branch,
how full the context window is, and how much of your usage limit is left. That is your
cost and context meter for the whole course.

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

## 9. Clone the course repo

**Keep code in `~/code`, not in Desktop, Documents or Downloads.** Those folders are often
synced to iCloud, which slows down git and can corrupt `.git` folders.

1. On GitHub, fork `GujaLomsadze/Data-Engineering-Course-Materials`.
2. Replace `<your-username>`:

```bash
mkdir -p ~/code && cd ~/code
git clone git@github.com:<your-username>/Data-Engineering-Course-Materials.git
cd Data-Engineering-Course-Materials
code .
```

## Final check

Inside the course repo:

```bash
git --version
python3 --version            # 3.12+
uv --version
node --version
claude --version
pwd                          # /Users/<you>/code/...
```

All print something sensible? You are ready. Docker setup comes in a later lecture.

---

## Troubleshooting

1. **`brew: command not found` after installing Homebrew**
   Apple Silicon: you skipped the PATH lines in step 2. Run them, then reopen Terminal.

2. **`python3 --version` still shows 3.9**
   Run `uv python install 3.12 --default`, then `exec zsh`. Check that `which python3` prints
   a path in `~/.local/bin`.

3. **`sed: 1: ... invalid command code`**
   You used the Linux form `sed -i 's/...'`. On macOS it needs `sed -i '' 's/...'` (as written
   above).

4. **`claude: command not found`**
   Reopen Terminal or run `exec zsh`. Still missing: check that `~/.local/bin` is in your PATH
   (`echo $PATH`).

5. **`ssh -T git@github.com` says `Permission denied (publickey)`**
   The key was not added on GitHub, or a different one was. Run `pbcopy < ~/.ssh/id_ed25519.pub`
   and add it again (step 4).

Still stuck: bring the exact error message (copy it, no screenshots) to lecture 2.
