# AzureOps Toolkit

> One-command Linux environment on Azure: provision, harden, deploy, monitor, back up, and tear down, all with Bash and the Azure CLI.

![ShellCheck](https://github.com/<your-username>/azureops-toolkit/actions/workflows/shellcheck.yml/badge.svg)
![License](https://img.shields.io/badge/license-MIT-blue)
![Status](https://img.shields.io/badge/status-in%20progress-yellow)

<!-- Replace with your demo GIF once Day 7 is done -->
<!-- ![Demo](docs/demo.gif) -->

---

## Why This Project

I'm learning DevOps by building the full lifecycle of a Linux server on Azure, from an empty subscription to a hardened, monitored, backed-up web server. Everything is plain Bash plus the Azure CLI, so every step is visible and understandable.

**Building in public:** follow the daily progress in [`docs/devlog.md`](docs/devlog.md) and on [LinkedIn / X](#) <!-- add your post link -->.

---

## What It Does

| Script | Purpose |
|---|---|
| `provision.sh` | Creates resource group, VNet, subnet, NSG, public IP, and an Ubuntu VM (with cloud-init) |
| `harden.sh` | SSH key-only login, UFW firewall, fail2ban, unattended security upgrades |
| `deploy.sh` | Installs Nginx, deploys a sample app, supports rollback |
| `monitor.sh` | Checks CPU, memory, disk, and service health; sends webhook alerts (systemd timer) |
| `backup.sh` | Backs up to Azure Blob Storage with retention rotation |
| `teardown.sh` | Deletes every resource so the Azure bill stays near zero |

---

## Architecture

```mermaid
flowchart LR
    Dev[Developer Laptop<br/>Bash + Azure CLI] -->|provision.sh| RG[Azure Resource Group]
    subgraph RG[Azure Resource Group]
        VNet[VNet / Subnet] --> NSG[NSG<br/>22, 80, 443]
        NSG --> VM[Ubuntu VM<br/>Nginx + App]
        VM -->|backup.sh| Blob[(Blob Storage)]
    end
    VM -->|monitor.sh| Hook[Teams / Slack Webhook]
    GH[GitHub Actions<br/>ShellCheck CI] -.lint.-> Dev
```

<!-- Replace or supplement with a draw.io / Excalidraw diagram: docs/architecture.png -->

---

## Prerequisites

- Azure subscription (free tier works)
- [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) installed and logged in (`az login`)
- Bash 4+ (Linux, macOS, or WSL2)
- `jq`, `ssh`, `ssh-keygen`
- [ShellCheck](https://www.shellcheck.net/) (for local linting)
- A Teams or Slack incoming webhook URL (optional, for alerts)

---

## Quick Start

```bash
# 1. Clone
git clone https://github.com/<your-username>/azureops-toolkit.git
cd azureops-toolkit

# 2. Configure
cp .env.example .env
# edit .env with your values (never commit it)

# 3. Run the pipeline
./scripts/provision.sh
./scripts/harden.sh
./scripts/deploy.sh
./scripts/monitor.sh --install
./scripts/backup.sh

# 4. Clean up when done
./scripts/teardown.sh
```

> Scripts support `--help` and are written to be idempotent where possible.

---

## Repository Structure

```
azureops-toolkit/
├── README.md
├── .env.example
├── .gitignore
├── LICENSE
├── scripts/
│   ├── lib/
│   │   └── common.sh        # logging, error handling, helpers
│   ├── provision.sh
│   ├── harden.sh
│   ├── deploy.sh
│   ├── monitor.sh
│   ├── backup.sh
│   └── teardown.sh
├── cloud-init/
│   └── cloud-init.yaml
├── app/
│   └── index.html           # sample app to deploy
├── systemd/
│   ├── monitor.service
│   └── monitor.timer
├── docs/
│   ├── devlog.md
│   ├── architecture.png
│   └── demo.gif
└── .github/
    └── workflows/
        └── shellcheck.yml
```

---

## 7-Day Build Plan (2 hours/day)

Check off each item as you finish it. Post your daily update when the day is done.

### Pre-Day: Setup (15-20 min)

- [ ] Create the public GitHub repo `azureops-toolkit`
- [ ] Add `.gitignore` (include `.env`, `*.pem`, `*.key`, `*.log`) **before the first commit**
- [ ] Add `LICENSE` (MIT) and this README
- [ ] Create `.env.example` with placeholder values
- [ ] Create folder structure and `docs/devlog.md`
- [ ] Set up a GitHub Projects board with 7 day columns (optional)
- [ ] Publish the announcement post: goal, plan, repo link

---

### Day 1: Project Skeleton + `provision.sh`

**Goal:** One command creates the network and a VM.

- [ ] Run `az login` and confirm the right subscription with `az account show`
- [ ] Write `scripts/lib/common.sh`: `log_info`, `log_warn`, `log_error`, and a `trap` error handler
- [ ] Start every script with `set -euo pipefail`
- [ ] Load config from `.env` with defaults (`${VAR:-default}`)
- [ ] Create the resource group (with tags: `project=azureops`, `env=dev`)
- [ ] Create VNet and subnet
- [ ] Create NSG with rules for SSH (22) and HTTP (80), with correct priorities
- [ ] Create public IP and NIC
- [ ] Create an Ubuntu VM (B1s) with SSH key injection
- [ ] Make the script idempotent: check if a resource exists before creating it
- [ ] Add a `--help` flag
- [ ] Print the VM public IP at the end
- [ ] Test: SSH into the VM
- [ ] Commit, update devlog, post update: *"One command to create a VM, VNet, and NSG on Azure"*

**Concepts:** Azure CLI, resource groups, VNets, NSGs, SSH keys, Bash functions, `trap`, idempotency

---

### Day 2: cloud-init + `harden.sh`

**Goal:** The server is secure from first boot.

- [ ] Write `cloud-init/cloud-init.yaml` (create a non-root user, install base packages, `apt update`)
- [ ] Pass cloud-init to the VM via `--custom-data` in `provision.sh`
- [ ] Write `harden.sh` that runs on the VM over SSH
- [ ] Disable SSH password login and root login in `sshd_config`
- [ ] **Keep a second SSH session open before restarting sshd** (to avoid locking yourself out)
- [ ] Configure UFW: default deny incoming, allow 22/80/443
- [ ] Install and configure fail2ban for SSH
- [ ] Enable unattended security upgrades
- [ ] Verify with `ss -tlnp`, `ufw status`, and `fail2ban-client status sshd`
- [ ] Test: password login fails, key login works
- [ ] Commit, update devlog, post update: *"What I learned hardening SSH"* (include one mistake)

**Concepts:** cloud-init, sshd_config, UFW, fail2ban, least privilege, remote execution over SSH

---

### Day 3: `deploy.sh` (Nginx + Rollback)

**Goal:** Deploy a sample app and roll back safely.

- [ ] Create a simple `app/index.html` showing a version number
- [ ] Install Nginx on the VM (idempotent)
- [ ] Copy the app to a versioned release folder (`/var/www/releases/<timestamp>`)
- [ ] Point a `current` symlink to the newest release
- [ ] Configure the Nginx server block to serve `/var/www/current`
- [ ] Run `nginx -t` before every reload
- [ ] Add a health check (`curl -f` on the public IP) after deploy
- [ ] Implement `--rollback` to switch the symlink to the previous release
- [ ] Auto-rollback if the health check fails
- [ ] Keep only the last N releases
- [ ] Test: deploy v1, deploy v2, roll back to v1
- [ ] Commit, update devlog, post update: *"Nginx deploy + rollback demo"* (GIF)

**Concepts:** Nginx, symlink-based releases, health checks, rollback strategy, `curl`, `scp`/`rsync`

---

### Day 4: `monitor.sh` + systemd Timer + Alerts

**Goal:** Get alerted before users notice a problem.

- [ ] Check CPU load (`/proc/loadavg` or `top -bn1`)
- [ ] Check memory (`free -m`)
- [ ] Check disk usage (`df -h /`)
- [ ] Check that Nginx is running (`systemctl is-active nginx`)
- [ ] Check the HTTP endpoint (`curl` status code)
- [ ] Make thresholds configurable (e.g. `CPU_WARN=80`, `DISK_WARN=85`)
- [ ] Send alerts to a Teams/Slack webhook with `curl` and JSON
- [ ] Add alert cooldown so you don't get spammed
- [ ] Write `systemd/monitor.service` and `systemd/monitor.timer` (every 5 min)
- [ ] Add `--install` to copy and enable the timer on the VM
- [ ] Test: trigger an alert with `stress-ng` or by stopping Nginx
- [ ] Check logs with `journalctl -u monitor.service`
- [ ] Commit, update devlog, post update: *"Alert firing in Teams/Slack"* (screenshot, redacted)

**Concepts:** `/proc`, `awk`, systemd services and timers, webhooks, `journalctl`, thresholds and cooldowns

---

### Day 5: `backup.sh` (Azure Blob Storage)

**Goal:** Automated backups with retention, and a tested restore.

- [ ] Create a storage account and a private Blob container (add to `provision.sh` or a separate setup step)
- [ ] Use Azure AD login (`--auth-mode login`) or a short-lived SAS token. **Do not hardcode account keys**
- [ ] Create a compressed archive (`tar -czf`) of the web root and config files
- [ ] Name backups with timestamps (`backup-YYYYMMDD-HHMMSS.tar.gz`)
- [ ] Upload with `az storage blob upload`
- [ ] Implement retention: delete backups older than N days or keep the last N
- [ ] Add `--restore <backup-name>` to download and extract
- [ ] Add `--list` to show available backups
- [ ] Test: back up, delete a file, restore, verify
- [ ] Schedule with a systemd timer (daily)
- [ ] Commit, update devlog, post update: *"Backup and restore walkthrough"*

**Concepts:** Blob Storage, `tar`, retention logic, authentication options (RBAC vs SAS vs keys), restore testing

---

### Day 6: CI, Logging, Error Handling, `teardown.sh`

**Goal:** Make it professional and safe to run repeatedly.

- [ ] Run `shellcheck scripts/*.sh` locally and fix all warnings
- [ ] Write `.github/workflows/shellcheck.yml` to lint on every push and PR
- [ ] Add the CI badge to the top of this README
- [ ] Write `teardown.sh` to delete the resource group (with a confirmation prompt and `--yes` flag)
- [ ] Verify teardown leaves nothing behind (`az resource list`)
- [ ] Standardize logging across all scripts (timestamps and levels)
- [ ] Add input validation and clear error messages
- [ ] Add `--help` to every script
- [ ] Make sure no secrets exist in git history (`git log -p | grep -i key`)
- [ ] Add a `Makefile` or `run-all.sh` wrapper (optional)
- [ ] Commit, update devlog, post update: *"ShellCheck found N issues, before and after"*

**Concepts:** ShellCheck, GitHub Actions, safe teardown, input validation, secrets hygiene

---

### Day 7: Polish, Document, Demo, Ship

**Goal:** Make the repo something a recruiter can understand in 60 seconds.

- [ ] Record an end-to-end demo with asciinema/VHS (provision to deploy to alert to backup to teardown)
- [ ] Export it as a GIF and add it to the top of the README
- [ ] Create the architecture diagram (draw.io/Excalidraw) and save it as `docs/architecture.png`
- [ ] Fill in the "Cost" section below with real numbers
- [ ] Fill in "What I Learned" and "Known Limitations"
- [ ] Test the quick start from a **fresh clone** on a clean machine or WSL
- [ ] Redact any IPs, subscription IDs, or emails in screenshots and logs
- [ ] Tag a release: `git tag v1.0.0 && git push --tags`, then create a GitHub Release
- [ ] Pin the repo on your GitHub profile
- [ ] Add the repo to your resume, LinkedIn Featured section, and profile README
- [ ] Publish the final post: demo video, repo link, top 3 lessons
- [ ] (Optional) Write a blog post on Dev.to/Hashnode

---

## Estimated Cost

| Resource | Size | Approx. Cost |
|---|---|---|
| Ubuntu VM | Standard_B1s | ~₹X / day <!-- fill in --> |
| Public IP | Basic/Standard | ~₹X / day |
| Blob Storage | Hot, <1 GB | negligible |

> Always run `./scripts/teardown.sh` after demos. Set a budget alert in Azure Cost Management.

---

## Security Notes

- `.env`, keys, and tokens are git-ignored and never committed
- SSH is key-only; root login is disabled
- Only required ports are open (22, 80, 443)
- Backups use RBAC or short-lived SAS tokens, not account keys
- Consider restricting SSH to your own IP in the NSG

---

## What I Learned

<!-- Fill this in on Day 7 -->
- 
- 
- 

## Known Limitations

<!-- Be honest, since this shows maturity -->
- Single VM, no high availability
- Bash only; no state tracking like Terraform
- 

## Future Work

- [ ] Terraform version with a comparison to the Bash approach
- [ ] Azure Key Vault for secrets
- [ ] `bats` test suite for the scripts
- [ ] Azure Monitor / Log Analytics integration
- [ ] HTTPS with Let's Encrypt
- [ ] Azure DevOps pipeline version

---

## Resume Bullets

- Built a Bash/Azure CLI toolkit that provisions and hardens a Linux VM, deploys Nginx, and configures monitoring and backups with a single command.
- Automated server hardening (SSH, UFW, fail2ban) and Blob Storage backups with a retention policy; integrated ShellCheck CI via GitHub Actions.

---

## License

MIT. See [LICENSE](LICENSE).

## Author

**Your Name**: [LinkedIn](#) | [GitHub](#) | [Blog](#)
