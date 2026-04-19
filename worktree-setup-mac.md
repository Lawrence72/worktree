# Worktree Dev Environment Setup & Reference Guide — macOS

A complete guide to setting up Git worktrees with Vagrant, wildcard DNS, and Apache on macOS — so every feature branch gets its own URL automatically with zero ongoing config.

---

## Overview

This setup gives you:

- One running Vagrant VM with your database and services
- All worktrees mounted into the VM automatically
- Wildcard DNS so every branch gets its own URL (e.g. `feature-payments.mysite.local`)
- Shared config files copied into each new worktree automatically
- A single `worktree` command to create, commit, merge and close branches

**Workflow:** `worktree create my-feature` → code → hit `my-feature.mysite.local` immediately 🎉

> **Note:** Replace `mysite.local` throughout this guide with your own local domain name (e.g. `myapp.local`, `project.local`). Replace `192.168.56.11` with the private network IP you set in your Vagrantfile.

---

## Part 1 — Wildcard DNS with dnsmasq

dnsmasq runs locally on your Mac and resolves `*.mysite.local` to your Vagrant IP. You only set this up once — every new worktree URL just works from then on.

### Install & configure

```bash
brew install dnsmasq

# Point *.mysite.local to your Vagrant IP
echo "address=/.mysite.local/192.168.56.11" >> /usr/local/etc/dnsmasq.conf

# Start dnsmasq and register it to auto-start on reboot
sudo brew services start dnsmasq
```

### Tell macOS to use dnsmasq for your domain

```bash
sudo mkdir -p /etc/resolver
echo "nameserver 127.0.0.1" | sudo tee /etc/resolver/mysite.local
```

### Verify it's working

```bash
# All of these should resolve to 192.168.56.11
ping mysite.local
ping test.mysite.local
ping anything.mysite.local
```

> **Note:** You never need to touch `/etc/hosts` again. New worktree subdomain? It just works.

---

## Part 2 — Vagrantfile

The Vagrantfile lives in your main repo. The only line that changes per project is the worktrees `synced_folder` path — everything else stays the same.

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "your-box.box"
  config.vm.hostname = "mysite"

  # Private network — matches your dnsmasq IP
  config.vm.network "private_network", ip: "192.168.56.11"

  # Port forwarding
  config.vm.network "forwarded_port", guest: 80,   host: 8080, auto_correct: true
  config.vm.network "forwarded_port", guest: 3306, host: 3307, auto_correct: true

  # Main repo → /var/www
  config.vm.synced_folder ".", "/var/www/"

  # Worktrees — mount at the PROJECT level (the folder that contains your branch folders)
  # Change this path per project:
  config.vm.synced_folder "/Users/you/workspace/your-project", "/var/www/worktrees", create: true
end
```

> **Note:** The worktrees mount must point to the folder that *contains* your branch folders, not the branch folder itself.

### Directory structure inside the VM

```
/var/www/                    ← main repo (webroot at /var/www/public)
/var/www/worktrees/
    feature-payments/
        public/              ← feature-payments.mysite.local
    feature-api/
        public/              ← feature-api.mysite.local
    test/
        public/              ← test.mysite.local
```

---

## Part 2b — Docker (Alternative to Vagrant)

If you're using Docker instead of Vagrant the setup is very similar — you just use volumes instead of synced folders. Docker on Mac works best with `.test` domains instead of `.local` as macOS reserves `.local` for Bonjour/mDNS which causes resolution issues.

> **Note:** Replace `myapp.test` with your own local domain. Add a dnsmasq entry for `*.myapp.test` the same way as Part 1, just using your `.test` domain instead.

### DNS

```bash
# Add to dnsmasq config
echo "address=/.myapp.test/127.0.0.1" >> /usr/local/etc/dnsmasq.conf

# Resolver
sudo mkdir -p /etc/resolver
echo "nameserver 127.0.0.1" | sudo tee /etc/resolver/myapp.test

sudo brew services restart dnsmasq
```

> **Note:** Docker on Mac maps to `127.0.0.1` not a private network IP like Vagrant, since containers are accessed via port mapping on localhost.

### Project structure

```
your-project/
    Dockerfile
    apache.conf
    docker-compose.yml
    public/              ← main site webroot
```

### Dockerfile

```dockerfile
FROM php:8.3-apache

# Enable required Apache modules
RUN a2enmod vhost_alias rewrite

# Install PHP extensions
RUN docker-php-ext-install mysqli pdo pdo_mysql
```

### apache.conf

```apache
# ── Main site ───────────────────────────────────────────────────────────────
<VirtualHost *:80>
    ServerName myapp.test
    DocumentRoot /var/www/html/main

    <Directory /var/www/html/main>
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>

# ── Worktrees wildcard ──────────────────────────────────────────────────────
<VirtualHost *:80>
    ServerName worktrees.myapp.test
    ServerAlias *.myapp.test

    # %1 captures the subdomain — maps automatically to the branch folder name
    VirtualDocumentRoot /var/www/html/worktrees/%1/public

    <Directory /var/www/html/worktrees/*/public>
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

### docker-compose.yml

```yaml
version: '3.8'

services:
  php:
    build: .
    container_name: php83-dev
    ports:
      - "80:80"
    volumes:
      - ./public:/var/www/html/main
      # Mount at the PROJECT level — the folder containing your branch folders
      # Change this path per project:
      - /Users/you/workspace/your-project:/var/www/html/worktrees
      - ./apache.conf:/etc/apache2/sites-available/000-default.conf
    environment:
      - MYSQL_HOST=mysql
      - MYSQL_USER=phpuser
      - MYSQL_PASSWORD=phppass
      - MYSQL_DATABASE=phpdb
    depends_on:
      - mysql
    networks:
      - phpnet

  mysql:
    image: mysql:8.0
    container_name: mysql8-dev
    environment:
      - MYSQL_ROOT_PASSWORD=rootpass
      - MYSQL_USER=phpuser
      - MYSQL_PASSWORD=phppass
      - MYSQL_DATABASE=phpdb
    volumes:
      - mysqldata:/var/lib/mysql
    ports:
      - "3306:3306"
    networks:
      - phpnet

volumes:
  mysqldata:

networks:
  phpnet:
    driver: bridge
```

### Directory structure inside the container

```
/var/www/html/main/              ← main repo webroot
/var/www/html/worktrees/
    feature-payments/
        public/                  ← feature-payments.myapp.test
    feature-api/
        public/                  ← feature-api.myapp.test
```

### Starting and stopping

```bash
# Start
docker compose up -d

# Stop
docker compose down

# Restart after config changes
docker compose down && docker compose up -d --build
```

> **Note:** Unlike Vagrant, Docker doesn't need a reload when you add a new worktree — the whole workspace folder is already mounted so new branches appear in the container automatically. 🎉

---

## Part 3 — Apache Configuration

Two virtual hosts — one for your main repo, one wildcard that handles all worktrees automatically. This config lives inside the Vagrant box and never needs to change.

### Enable the vhost_alias module

```bash
sudo a2enmod vhost_alias
sudo systemctl restart apache2
```

### Virtual host config

Edit `/etc/apache2/sites-available/000-default.conf` inside the VM:

```apache
# ── Main repo ──────────────────────────────────────────────────────────────
<VirtualHost *:80>
    ServerName mysite.local
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/public
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined

    <Directory /var/www/public>
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>

# ── Worktrees wildcard ──────────────────────────────────────────────────────
<VirtualHost *:80>
    ServerName worktrees.mysite.local
    ServerAlias *.mysite.local
    ServerAdmin webmaster@localhost

    # %1 captures the subdomain — maps automatically to the branch folder name
    VirtualDocumentRoot /var/www/worktrees/%1/public

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined

    <Directory /var/www/worktrees>
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

> **Note:** `AllowOverride All` lets your framework's `.htaccess` handle its own rewrites cleanly inside each worktree without clashing with the vhost config.

---

## Part 4 — Worktree Script

### Install the script

```bash
cp worktree ~/bin/worktree
chmod +x ~/bin/worktree
```

### Add the shell function to ~/.zshrc

The script needs to be sourced (not just executed) so that `cd` commands work in your current shell:

```bash
# Add this to ~/.zshrc
worktree() { source ~/bin/worktree "$@"; }

# Then reload your shell
source ~/.zshrc
```

### Commands

| Command | Description |
|---|---|
| `worktree create <branch>` | Create a new worktree, copy shared files, optionally run composer/npm install |
| `worktree commit <branch> [msg]` | Stage all changes and commit in the named worktree |
| `worktree merge <branch>` | Merge branch into main and optionally push to origin |
| `worktree close <branch>` | Guided close: commit, merge, remove worktree, delete branch |
| `worktree close <branch> --discard` | Force close, discarding any uncommitted changes |
| `worktree list` | Show all active worktrees and their paths |

---

## Part 5 — Project Config (.worktree-config)

Each project has a `.worktree-config` file in the repo root. This tells the worktree script where to create worktrees and which files to copy into each new one.

### .worktree-config.example ← commit this

```bash
# Copy to .worktree-config and adjust for your machine.
# Add .worktree-config to .gitignore — only the example is committed.

# Where worktrees are created on your Mac
WORKTREE_HOME="/Users/you/workspace"

# Optional — printed after worktree create and in worktree list
WORKTREE_BASE_URL="http://feature.mysite.local"

# Files/folders to copy from main repo into each new worktree.
# Paths are relative to the repo root.
SHARED_ITEMS=(
    "src/config/config.ini"
    "var"
)
```

### .gitignore additions

```
.worktree-config
```

### First time setup on a new machine

```bash
cp .worktree-config.example .worktree-config
# Edit with your local paths
nano .worktree-config
```

---

## Part 6 — Day to Day Workflow

### Starting a new feature

```bash
# From your main repo root
worktree create feature-payments

# Script will:
#  1. Create the git worktree
#  2. Copy config.ini and var/ across
#  3. Offer to run composer install
#  4. cd into the new worktree
#  5. Print the URL: http://feature-payments.mysite.local
```

### Committing work

```bash
# With a message
worktree commit feature-payments "Add payment gateway integration"

# Without a message — will prompt you
worktree commit feature-payments
```

### Merging and closing

```bash
# Merge into main and clean up in one guided flow
worktree close feature-payments

# The script will:
#  1. Check for uncommitted changes (offer to commit)
#  2. Check for unmerged commits (offer to merge into main)
#  3. Remove the worktree
#  4. Offer to delete the branch
```

### Checking what's active

```bash
worktree list
```

---

## Part 7 — Troubleshooting

### 404 on a worktree URL

- Check the branch folder exists in `/var/www/worktrees/` inside the VM
- Make sure `vagrant reload` has been run after Vagrantfile changes
- Check `a2enmod vhost_alias` has been run
- Tail the Apache error log: `sudo tail -50 /var/log/apache2/error.log`

### Config file not found error

The worktree was likely created before `SHARED_ITEMS` was configured. Copy manually:

```bash
cp ~/Documents/GitHub/project/src/config/config.ini \
   ~/workspace/project/branch/src/config/
```

### Stale worktree entries

```bash
# Clean up worktrees whose folders no longer exist
git worktree prune

# Force remove a specific worktree
git worktree remove /path/to/worktree --force
```

### dnsmasq not resolving

```bash
# Check it's running
sudo brew services list

# Restart if needed
sudo brew services restart dnsmasq

# Flush macOS DNS cache
sudo dscacheutil -flushcache && sudo killall -HUP mDNSResponder
```
