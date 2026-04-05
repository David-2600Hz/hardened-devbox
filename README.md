# Isolated Dev VM on Proxmox - macOS Ubuntu Developer Guide

> A repeatable, security-first guide for spinning up an Ubuntu 24.04 development VM on Proxmox VE (PVE) and wiring it up to your Mac.
>
> **Why bother?** npm supply chain attacks are real and getting worse. In March 2026, `axios` (one of the most widely used JavaScript packages) was compromised with a Remote Access Trojan (RAT). It ran automatically, silently, on every `npm install`. An isolated VM means malicious postinstall scripts run inside a sandbox, not on the machine with your credentials, keys, and personal data.
>
> This guide gets you from zero to a fully configured, VS Code-connected dev VM with hardened npm defaults. Follow top to bottom. Everything after the XFCE section is optional.

---


## Do You Need Expensive Hardware? No.

A common pushback on this setup is cost... "I can't afford a dedicated server." You probably already have everything you need.

**Any PC with 32 GB of RAM can run Proxmox and host multiple dev VMs.** An old desktop, a decommissioned work laptop, a mini PC ...if it has 32 GB RAM and can boot from a USB drive, it's a viable Proxmox host. Proxmox itself is free and open source.

The reason this works better than it sounds is how Proxmox handles resources:

### Memory overallocation (ballooning).
Proxmox uses a technology called memory ballooning, which means VMs only consume the RAM they're actually using, not the RAM they're *configured* for. A VM set to 16 GiB that's sitting idle running a couple of Node processes might only actually hold 4-5 GiB of real RAM.  

On a 32 GiB host you could comfortably run two or three such VMs simultaneously ...as long as their combined real usage stays under the physical limit. If you hit the ceiling, Proxmox will start swapping, which is a sign to shut down a VM you're not using rather than a sign you need more hardware.

### Thin-provisioned storage. 
VM disks are created as thin-provisioned by default ...a VM with a 128 GiB disk only uses the storage that's actually written to it. A fresh Ubuntu install with dev tools is typically 10-15 GiB on disk. On a 500 GiB drive you can have many VMs that would be physically impossible if storage were allocated upfront.

### In practice:
On a 32 GiB host, you could run two dev VMs side by side without issue. You could configure a third and just not run it at the same time as the others. The cost of the whole setup is the cost of an old PC ...often $0 if you have a spare machine sitting in a closet.

> [!NOTE]
> **This guide assumes you already have Proxmox running.** If you need to set up a Proxmox host from scratch, that's a separate process (and a separate guide). The short version: download the Proxmox VE ISO, flash it to a USB drive, boot your PC from it, and follow the installer. The whole process takes about 20 minutes.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Create the VM](#1-create-the-vm)
3. [Set a Static IP](#2-set-a-static-ip)
4. [Install OpenSSH](#3-install-openssh)
5. [Import Your Mac SSH Key](#4-import-your-mac-ssh-key-mac--vm-login)
6. [Base Packages](#5-base-packages)
7. [QEMU Guest Agent](#6-configure-qemu-guest-agent)
8. [Git & GitHub Configuration](#7-git--github-configuration)
9. [Install NVM](#8-install-nvm-node-version-manager)
10. [Install Node + npm](#9-install-node--npm-via-nvm)
11. [Fix PATH](#10-fix-path-for-vs-code--cli-tools)
12. [npm Security Hardening](#11-npm-security-hardening)
13. [AI CLI Tools (Optional)](#12-ai-cli-tools-optional)
14. [VS Code Remote-SSH](#13-vs-code-remote-ssh)
15. [Mental Model - Keep the Mac Clean](#14-mental-model---keep-the-mac-clean)
16. [Optional: XFCE Desktop GUI](#optional-install-xfce--xrdp-desktop-gui)
17. [Quick Reference](#quick-reference)

---

## Prerequisites

- A running **Proxmox VE** host on your local network
- **Ubuntu 24.04.4 Server** ISO downloaded to your Proxmox ISO storage 
  - (`ubuntu-24.04.4-live-server-amd64.iso`)
- A **Mac** with VS Code and the [Remote - SSH extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh)
- A GitHub account with at least one SSH key already set up on your Mac

---

## 1. Create the VM

In the Proxmox web UI, create a new VM with these specifications. Adjust memory, cores, and disk to match your host hardware ...the values below are a solid starting point for a dev workload.

| Hardware | Spec |
|---|---|
| Memory | 16 GiB (minimum 8 GiB) |
| Processors | 4 cores (1 socket) ...set CPU type to `host` |
| BIOS | OVMF (UEFI) |
| Machine | q35 |
| SCSI Controller | VirtIO SCSI single |
| CD/DVD Drive | `ubuntu-24.04.4-live-server-amd64.iso` |
| Hard Disk | 64–256 GiB, `discard=on`, `iothread=1`, `ssd=1` (if on SSD storage) |
| Network Device | `virtio`, bridged to your LAN bridge (e.g. `vmbr0`), firewall enabled |
| EFI Disk | 528 KiB, `efitype=4m`, `pre-enrolled-keys=1` |

> [!TIP]
> Enable the Proxmox firewall at the network device level. It won't restrict anything by default, but it means you can add rules later without reconfiguring the NIC.

---

## 2. Set a Static IP

**Preferred:** configure the static IP during the Ubuntu installation wizard ...you won't need to touch Netplan afterwards.

**Alternate: configure post-install via Netplan**

1. Find your network interface name:
   ```bash
   ip a
   ```
   Look for something like `ens18`, `eth0`, or `enp0s3`.

2. Edit the Netplan config:
   ```bash
   sudo nano /etc/netplan/01-netcfg.yaml
   ```

3. Replace the contents with the following (use **spaces**, not tabs):
   ```yaml
   network:
     version: 2
     renderer: networkd
     ethernets:
       ens18:                   # Replace with your interface name
         dhcp4: no
         addresses:
           - 192.168.1.50/24    # Your chosen static IP
         routes:
           - to: default
             via: 192.168.1.1   # Your router/gateway IP
         nameservers:
           addresses:
             - 1.1.1.1
             - 8.8.8.8
   ```

4. Apply:
   ```bash
   sudo netplan apply
   ```

> [!IMPORTANT]
> **Pick an IP outside your router's DHCP range** to avoid conflicts. Check your router's admin page to find the DHCP range, then choose an address outside it.

---

## 3. Install OpenSSH

Select **"Install OpenSSH server"** during the Ubuntu installation wizard. This is the only way you'll be connecting to the VM.

If you missed it during install:
```bash
sudo apt install -y openssh-server
sudo systemctl enable ssh
sudo systemctl start ssh
```

---

## 4. Import Your Mac SSH Key (Mac → VM Login)

This lets you SSH into the VM from your Mac without a password prompt.

### 4a. On your Mac ...check for an existing key

```bash
ls ~/.ssh
```

Look for `id_ed25519_vm` and `id_ed25519_vm.pub`. If they don't exist, generate them:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_vm -C "mac-to-vm"
```

### 4b. On your Mac ...add to `~/.ssh/config`

Open (or create) `~/.ssh/config`:

```
Host dev-vm
    HostName 192.168.1.50          # Your VM's static IP from step 2
    User <your-vm-username>        # The user you created during Ubuntu install
    IdentityFile ~/.ssh/id_ed25519_vm
    AddKeysToAgent yes
    UseKeychain yes
    ForwardAgent yes               # ← Forwards your GitHub SSH keys to the VM
```

> [!NOTE]
> **What `ForwardAgent yes` does:** When you SSH into the VM, your Mac's SSH agent is accessible from inside the VM session. This means git on the VM can authenticate to GitHub using keys that exist only on your Mac ...no private keys are ever copied to the VM.
>
> `ForwardAgent yes` is safe on a trusted local LAN VM you control. Do not use it for remote/cloud VMs you don't fully control.

### 4c. Copy your public key to the VM

```bash
ssh-copy-id -i ~/.ssh/id_ed25519_vm.pub <your-vm-username>@192.168.1.50
```

This appends your Mac's public key to `~/.ssh/authorized_keys` on the VM. Your private key never leaves the Mac.

### 4d. Test

```bash
ssh dev-vm
```

You should be logged in without a password prompt.

---

## 5. Base Packages

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl build-essential htop unzip jq
```

---

## 6. Configure QEMU Guest Agent

This lets Proxmox see live VM stats (RAM, CPU, IP address) in the dashboard and enables clean guest shutdowns from the PVE UI.

```bash
sudo apt install -y qemu-guest-agent
sudo systemctl enable qemu-guest-agent
sudo systemctl start qemu-guest-agent
sudo systemctl status qemu-guest-agent   # Should show: active (running)
```

---

## 7. Git & GitHub Configuration

### How GitHub auth works from the VM

Your Mac has one or more GitHub SSH keys. The `ForwardAgent yes` you configured in step 4b means your Mac's SSH agent is available inside the VM session. Git on the VM can authenticate to GitHub transparently ...using keys that only exist on your Mac.

**Mental model:** Your Mac is the keyring. The VM borrows it over the SSH tunnel.

---

### 7a. Basic git identity (on VM)

```bash
git config --global user.name "your-github-username"
git config --global user.email "your-github-email@example.com"
git config --global init.defaultBranch main
git config --global core.excludesfile ~/.gitignore_global
```

> [!TIP]
> **Use your GitHub no-reply email** if you prefer to keep your real email private. Find it at GitHub → Settings → Emails. It looks like `12345678+your-username@users.noreply.github.com`.

---

### 7b. Copy your GitHub public key to the VM

The VM needs the `.pub` (public) file so SSH knows which key to offer from the forwarded agent. The private key stays on your Mac.

On your Mac:
```bash
scp ~/.ssh/id_github.pub <your-vm-username>@192.168.1.50:~/.ssh/
```

If you have multiple GitHub keys (personal, work, etc.), copy each `.pub` file.

---

### 7c. SSH config on VM ...GitHub host alias

```bash
mkdir -p ~/.ssh
nano ~/.ssh/config
```

Add:
```
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_github
    IdentitiesOnly yes
```

Set correct permissions:
```bash
chmod 600 ~/.ssh/config
```

---

### 7d. Load your GitHub key into the Mac's SSH agent

The forwarded agent only carries keys that are loaded at connection time. Run this on your Mac before SSHing in:

```bash
ssh-add --apple-use-keychain ~/.ssh/id_github
ssh-add -l    # Confirm it's listed
```

> [!NOTE]
> **This persists across reboots.** The `--apple-use-keychain` flag stores the key in macOS Keychain, so it's available automatically after a restart. You only need to do this once.

---

### 7e. Test GitHub auth from the VM

Open a **fresh** SSH session (agent forwarding is captured at connect time):

```bash
ssh -T git@github.com
# Expected: Hi your-username! You've successfully authenticated, but GitHub does not provide shell access.
```

> [!NOTE]
> **About exit code `1`:** SSH to GitHub always exits with code 1 ...GitHub authenticates you but immediately closes the shell connection. This is expected and not an error.

---

### 7f. Global `.gitignore` on the VM

```bash
nano ~/.gitignore_global
```

Paste:
```
# macOS
.DS_Store
.AppleDouble
.LSOverride

# VS Code
.vscode/
*.code-workspace

# Node
node_modules/
npm-debug.log*
.env
.env.local
.env.*.local

# Build output
dist/
build/
.next/
out/

# Logs
*.log

# OS
Thumbs.db
```

---

### 7g. Shell helpers ...`gh-link` and `gh-check`

These helpers make it faster to wire a new local repo up to its GitHub remote.

- **`gh-check`** ...prints the `git remote add origin` command that would be used. Read-only, no changes made.
- **`gh-link`** ...runs it: sets the remote origin for the current repo.

Append to `~/.bashrc`:
```bash
nano ~/.bashrc
```

Add at the bottom:
```bash
# ── Git / GitHub Helpers ───────────────────────────────────────────────────────

# gh-check: preview which remote URL would be used (read-only)
gh-check() {
  local project_name=$(basename "$PWD")
  local remote_url="git@github.com:your-github-username/${project_name}.git"
  echo "PROPOSED COMMAND:"
  echo "git remote add origin $remote_url"
}

# gh-link: set the remote origin for this repo
gh-link() {
  local project_name=$(basename "$PWD")
  git remote add origin "git@github.com:your-github-username/${project_name}.git"
  echo "Remote 'origin' set."
  git remote -v
}
```

> [!IMPORTANT]
> **Customize the username** ...replace `your-github-username` with your actual GitHub handle. If you work with multiple GitHub accounts (personal + work), see [Appendix A: Multiple GitHub Identities](#appendix-a-multiple-github-identities).

Reload:
```bash
source ~/.bashrc
```

---

### 7h. Project directory structure

```bash
mkdir -p ~/Dev/Personal
mkdir -p ~/Dev/Work
```

---

### 7i. Typical new project workflow on the VM

```bash
# 1. Create the repo on GitHub.com (via browser on Mac)

# 2. On VM ...navigate to the right directory
cd ~/Dev/Personal
mkdir my-new-project && cd my-new-project

# 3. Initialize git
git init

# 4. Preview the remote URL that will be used
gh-check

# 5. Wire up the remote
gh-link

# 6. Add, commit, push
git add .
git commit -m "Initial commit"
git push -u origin main
```

Cloning an existing repo:
```bash
git clone git@github.com:your-github-username/my-repo.git
```

---

## 8. Install NVM (Node Version Manager)

> [!NOTE]
> **Why NVM instead of `apt install nodejs`?** The apt package is typically 2–3 major versions behind. NVM gives you current LTS Node and lets you switch versions per project.

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
source ~/.bashrc
nvm --version    # Verify
```

---

## 9. Install Node + npm (via NVM)

```bash
nvm install --lts
nvm alias default lts/*
node -v    # Verify
npm -v     # Verify
```

---

## 10. Fix PATH (for VS Code + CLI Tools)

VS Code's Remote-SSH terminal needs this to find tools installed in `~/.local/bin`. Append to `~/.bashrc`:

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

export PATH="$HOME/.local/bin:$PATH"
```

Reload:
```bash
source ~/.bashrc
```

---

## 11. npm Security Hardening

> [!WARNING]
> **Why this section exists.** On March 31, 2026, `axios@1.14.1` was published to npm containing a backdoor that downloaded a Remote Access Trojan (RAT) via a `postinstall` script. The RAT ran automatically and silently on every `npm install` that pulled the affected version. The package had 50M+ weekly downloads.
>
> This wasn't the first npm supply chain attack and it won't be the last. The steps below make you significantly harder to hit ...without meaningfully changing your day-to-day workflow.

---

### How `postinstall` attacks work

When you run `npm install`, npm executes `postinstall` scripts defined in each package's `package.json`. These scripts run with your user's full permissions: they can read files, make network requests, spawn processes, and write to disk. Attackers inject malicious code here because it runs immediately and invisibly during a routine development task.

**`--ignore-scripts` is your primary defense.** It tells npm to download all package files but skip execution of all `postinstall`, `install`, and `preinstall` scripts. Most packages work perfectly. A small number of packages that compile native binaries (Prisma, esbuild, Puppeteer) require a one-time manual step after install ...documented below.

---

### Step A - Global `.npmrc`

This applies `--ignore-scripts` and a minimum release age check to every `npm install` on this machine:

```bash
echo "ignore-scripts=true" >> ~/.npmrc
echo "audit=true" >> ~/.npmrc
echo "min-release-age=7" >> ~/.npmrc
```

| Setting | What it does |
|---|---|
| `ignore-scripts=true` | Blocks all postinstall/install/preinstall scripts globally |
| `audit=true` | Runs `npm audit` automatically after every install |
| `min-release-age=7` | Refuses to install packages published less than 7 days ago |

> **`min-release-age` catches staging attacks.** In the axios attack, the fake dependency `plain-crypto-js` was published to npm 18 hours before the malicious axios versions appeared. A 7-day minimum would have blocked both.

---

### Step B - Shell Aliases

Add safe install aliases to `~/.bashrc`:

```bash
nano ~/.bashrc
```

Add:
```bash
# ── npm / Node Helpers ─────────────────────────────────────────────────────────

# ni: install with scripts blocked + audit
alias ni="npm install --ignore-scripts && npm audit"

# nci: strict install from lockfile with scripts blocked + audit
alias nci="npm ci --ignore-scripts && npm audit"
```

Reload:
```bash
source ~/.bashrc
```

Use `ni` instead of `npm install` and `nci` instead of `npm ci` from here on.

> [!IMPORTANT]
> **`npm ci` vs `npm install`:** `npm ci` deletes `node_modules` first, then installs exactly what's in your `package-lock.json`. It fails if the lockfile is missing or out of sync. For any project that already has a lockfile, `nci` is the safer choice ...it can't accidentally grab a newer `^` version that might be compromised.

---

### Step C - Install Socket.dev CLI

[Socket.dev](https://socket.dev) scans npm packages for supply chain risk before you install them. It flags suspicious new packages, unusual postinstall scripts, and known malicious behavior.

```bash
npm install -g @socket/cli
```

**Usage:**
```bash
# Use instead of npm install for any new project
socket npm install

# Scan an existing project
socket npm audit

# Check a specific package before adding it
socket npm pack <package-name>
```

> **`socket npm install` wraps `npm install`** ...it runs the same install but first analyses each package being added and warns or blocks anything suspicious. Treat it as your last line of defence before `--ignore-scripts`.

---

### Step D - Per-project Override (for packages that need postinstall)

Some packages compile native binaries during install and genuinely need postinstall to run. Common examples:

| Package | Why it needs postinstall |
|---|---|
| `prisma` / `@prisma/client` | Generates the Prisma client and downloads query engine binaries |
| `esbuild` | Downloads a platform-specific binary |
| `puppeteer` | Downloads a headless Chromium binary |

For these projects, add a `.npmrc` file at the project root to override the global setting:

```bash
# At the root of the specific project
echo "ignore-scripts=false" > .npmrc
```

Then run postinstall steps manually as needed ...for example, after installing Prisma:
```bash
npx prisma generate
```

This scoped override means scripts only run where you've explicitly opted in, not globally.

---

### Step E - Safe Process for Evaluating New Tools

Before running `npm install` on anything unfamiliar:

1. **Check the GitHub repo** ...look at stars, recent commits, open issues, and who's maintaining it.
2. **Scan it with Socket** before installing: `socket npm pack <package-name>`
3. **Read `package.json`** ...check `dependencies` for any unfamiliar package names. One unexpected dependency is a red flag.
4. **Use a throwaway container for risky exploration:**
   ```bash
   docker run -it --rm node:20 bash
   # Install and test inside the container
   # Your Mac and VM are completely isolated from whatever runs in here
   ```

---

### The npm Security Posture at a Glance

| Layer | What it does |
|---|---|
| `~/.npmrc` `ignore-scripts=true` | Blocks all postinstall scripts globally |
| `~/.npmrc` `min-release-age=7` | Filters out packages published less than 7 days ago |
| `ni` / `nci` aliases | Enforces `--ignore-scripts` and runs audit on every install |
| Socket CLI | Pre-install supply chain risk analysis |
| Isolated VM | If something slips through, it runs in the VM, not on your Mac |
| Per-project `.npmrc` `ignore-scripts=false` | Surgical opt-in for projects that need native binary compilation |

The VM isolation is your backstop. The npm hardening is the layer before it. Defense in depth.

---

## 12. AI CLI Tools (Optional)

### Claude CLI

```bash
curl -fsSL https://claude.ai/install.sh | bash
which claude    # Verify
```

**Authentication:** The CLI outputs a URL and a one-time code. Open the URL in your Mac browser, paste the code, and complete sign-in. The auth token is stored on the VM ...no password in the CLI.

**Set default model:**
```bash
mkdir -p ~/.config/claude
cat > ~/.config/claude/config.json << 'EOF'
{
  "model": "sonnet"
}
EOF
```

---

### OpenAI Codex CLI

```bash
npm install -g @openai/codex
codex --version    # Verify
```

Set your API key:
```bash
echo 'export OPENAI_API_KEY="your-key-here"' >> ~/.bashrc
source ~/.bashrc
```

---

### Google Gemini CLI

```bash
npm install -g @google/gemini-cli
gemini --version    # Verify
```

Set your API key:
```bash
echo 'export GOOGLE_API_KEY="your-key-here"' >> ~/.bashrc
source ~/.bashrc
```

---

## 13. VS Code Remote-SSH

### On your Mac

1. Install the **Remote - SSH** extension (by Microsoft)
2. `Cmd+Shift+P` → **"Remote-SSH: Connect to Host"**
3. Select `dev-vm` (the Host alias you configured in step 4b)
4. VS Code installs its server component on the VM and opens a remote workspace

### What runs where

| Component | Runs on |
|---|---|
| File explorer | VM filesystem |
| Integrated terminal | VM |
| npm / Node / git | VM |
| AI CLI tools | VM |
| VS Code extensions | VM (install them in the remote context) |
| VS Code UI | Mac |
| Keyboard & display | Mac |

Your Mac is the display and keyboard. Everything else ...including every `npm install` ...is on the VM.

---

## 14. Mental Model - Keep the Mac Clean

The whole point of this setup is isolation. Keep it clean:

| Sensitive item | Lives on |
|---|---|
| SSH private keys | Mac only |
| Cloud credentials / API keys | Mac only (until explicitly needed on VM) |
| GitHub auth | Mac SSH agent, forwarded to VM via `ForwardAgent yes` |
| Dev code (VM projects) | VM |
| Dev code (Mac projects) | Mac ...don't mix |

**Treat the VM as disposable.** If something goes wrong ...a suspicious install, unexpected behavior, a compromised package that got through ...you delete the VM and rebuild from this guide. That's the point. The rebuild takes less than an hour.

> [!TIP]
> Backups are your friend and are easy with Proxmox! 
> 
> Backup often and if you need to nuke the VM, you can easily restore to a previous state.

**Mac projects:** open in a regular local VS Code window.
**VM projects:** open in a Remote-SSH VS Code window.

Never mount Mac folders into the VM or mix local and remote filesystems. That path defeats the isolation.

---

## Optional: Install XFCE + XRDP (Desktop GUI)

Only needed if you want a full remote desktop (RDP) connection to the VM. Not required for the VS Code SSH workflow above.

### Install

```bash
sudo apt update
sudo apt install -y xfce4 xfce4-goodies xrdp dbus-x11
```

### Configure XRDP to use XFCE

```bash
echo xfce4-session > ~/.xsession
```

### Fix permissions

```bash
sudo adduser xrdp ssl-cert
```

### Ensure XRDP uses Xorg (not Wayland)

```bash
sudo sed -i 's/^test -x/#test -x/g' /etc/xrdp/startwm.sh
```

### Restart and enable

```bash
sudo systemctl restart xrdp
sudo systemctl enable xrdp
```

> [!WARNING]
> **RDP Drive Redirection:** RDP can redirect your Mac's local drives into the VM session, which defeats the isolation this guide is designed to provide. Disable drive redirection in your RDP client settings, or use SFTP for one-directional file transfer instead.

---

## Quick Reference

| Task | Command |
|---|---|
| SSH into VM | `ssh dev-vm` |
| Preview git remote URL for current dir | `gh-check` |
| Wire up remote origin for new repo | `gh-link` |
| Test GitHub auth | `ssh -T git@github.com` |
| Check git identity in current repo | `git config user.email` |
| Install packages (safe) | `ni` |
| Install from lockfile (safe) | `nci` |
| Supply chain scan before install | `socket npm install` |
| Scan existing project | `socket npm audit` |
| Reload shell config | `source ~/.bashrc` |
| Check npm config | `npm config list` |

---

## Appendix A: Multiple GitHub Identities

If you have more than one GitHub account (e.g. personal and a work org), you need to tell SSH which key to use for each account ...otherwise SSH picks whichever key it finds first and all operations land on the same identity.

### On your Mac ...load all keys into the agent

```bash
ssh-add --apple-use-keychain ~/.ssh/id_github_personal
ssh-add --apple-use-keychain ~/.ssh/id_github_work
ssh-add -l    # Confirm both are listed
```

### On your Mac ...`~/.ssh/config` host aliases

```
# Personal GitHub
Host github.com-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_github_personal
    IdentitiesOnly yes

# Work GitHub
Host github.com-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_github_work
    IdentitiesOnly yes
```

### Copy public keys to the VM

```bash
scp ~/.ssh/id_github_personal.pub <your-vm-username>@192.168.1.50:~/.ssh/
scp ~/.ssh/id_github_work.pub <your-vm-username>@192.168.1.50:~/.ssh/
```

### VM `~/.ssh/config`

```
Host github.com-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_github_personal
    IdentitiesOnly yes

Host github.com-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_github_work
    IdentitiesOnly yes
```

### VM `~/.gitconfig` ...automatic identity switching by directory

```ini
[user]
    name = your-personal-github-username
    email = your-personal-github-email@example.com

[includeIf "gitdir:~/Dev/Work/"]
    path = ~/.gitconfig-work

[init]
    defaultBranch = main

[core]
    excludesfile = ~/.gitignore_global
```

Create `~/.gitconfig-work`:
```bash
cat > ~/.gitconfig-work << 'EOF'
[user]
    name = your-work-github-username
    email = your-work-github-email@example.com
EOF
```

### Update `gh-check` and `gh-link` for multiple identities

Replace the helpers from step 7g with this path-aware version:

```bash
gh-check() {
  local project_name=$(basename "$PWD")
  local current_path="$PWD"
  local remote_url=""

  if [[ "$current_path" == *"/Dev/Work/"* ]]; then
    remote_url="git@github.com-work:your-work-github-username/${project_name}.git"
  else
    remote_url="git@github.com-personal:your-personal-github-username/${project_name}.git"
  fi

  echo "PROPOSED COMMAND:"
  echo "git remote add origin $remote_url"
}

gh-link() {
  local project_name=$(basename "$PWD")
  local current_path="$PWD"

  if [[ "$current_path" == *"/Dev/Work/"* ]]; then
    git remote add origin "git@github.com-work:your-work-github-username/${project_name}.git"
  else
    git remote add origin "git@github.com-personal:your-personal-github-username/${project_name}.git"
  fi

  echo "Remote 'origin' set."
  git remote -v
}
```

### Test from a fresh SSH session

```bash
ssh -T git@github.com-personal
# Expected: Hi your-personal-username! You've successfully authenticated...

ssh -T git@github.com-work
# Expected: Hi your-work-username! You've successfully authenticated...
```

---


