New VPS as production server - where it will be CI/CD deployed.

Here’s a clean **Markdown version** you can save as `VPS_DEPLOYMENT_SETUP.md` in your repo or notes:

````markdown
# 🚀 VPS Deployment Setup with GitHub Actions + Deploy User

This guide describes how to set up a secure VPS deployment workflow using Docker, GitHub Actions, and a dedicated non-root user.

---

## 1. Generate SSH Key

On your local machine or CI:
```bash
ssh-keygen -t ed25519 -C "github-deploy" -f github_deploy_key
````

* `github_deploy_key` → private key (keep secret, add to GitHub Actions secret).
* `github_deploy_key.pub` → public key (install on VPS).

---

## 2. Connect to VPS as Root

On a fresh VPS (Hetzner etc.), usually only root is available:

```bash
ssh -i github_deploy_key root@<VPS_IP>
```

If this works, your key is installed for root.

---

## 3. Create a Dedicated Deploy User

```bash
adduser deploy
usermod -aG sudo deploy   # only if you want sudo rights
```

---

## 4. Add SSH Key for Deploy User

```bash
mkdir -p /home/deploy/.ssh
cp /root/.ssh/authorized_keys /home/deploy/.ssh/
chown -R deploy:deploy /home/deploy/.ssh
chmod 700 /home/deploy/.ssh
chmod 600 /home/deploy/.ssh/authorized_keys
```

Test login without password:

```bash
ssh -i github_deploy_key deploy@<VPS_IP>
```

---

## 5. Security Hardening (Optional but Recommended)

* Disable password login (key-only):
  Edit `/etc/ssh/sshd_config`:

  ```
  PasswordAuthentication no
  ```

  Then restart SSH:

  ```bash
  systemctl restart ssh
  ```

* Disallow root login via SSH:

  ```
  PermitRootLogin no
  ```

---

## 6. GitHub Secrets Setup

In your GitHub repo → **Settings → Secrets and variables → Actions**:

* `DEPLOY_KEY` → contents of `github_deploy_key` (private key).
* `DEPLOY_HOST` → VPS IP.
* `DEPLOY_USER` → `deploy`.

---

## 7. GitHub Actions Workflow Example

```yaml
name: Deploy

on:
  push:
    tags:
      - 'v*.*.*'    # deploy on version tags
  workflow_dispatch:  # manual trigger

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup SSH
        run: |
          mkdir -p ~/.ssh
          echo "${{ secrets.DEPLOY_KEY }}" > ~/.ssh/deploy_key
          chmod 600 ~/.ssh/deploy_key
          ssh-keyscan -H ${{ secrets.DEPLOY_HOST }} >> ~/.ssh/known_hosts

      - name: Deploy to VPS
        run: |
          ssh -i ~/.ssh/deploy_key ${{ secrets.DEPLOY_USER }}@${{ secrets.DEPLOY_HOST }} \
            "cd /var/www/myapp && git pull && docker compose up -d --build"
```

---

## ✅ Final Result

* Root is no longer used.
* `deploy` user handles deployments.
* GitHub Actions automatically deploys on tag push (`vX.Y.Z`) or manual trigger.
* Code is pulled and rebuilt inside Docker on the VPS.

---

```

Would you like me to also add a **section on recommended VPS directory structure** (e.g., `/var/www/myapp`, `/var/lib/docker/volumes`, logs) so you don’t have to think about where to put things each time?
```
