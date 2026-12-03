# All-in-One - VPS Platform in 5 minutes

![Platform Banner](banner.webp)

[![Quality Gate](https://github.com/aalekseenkov/all-in-one/actions/workflows/lint.yml/badge.svg)](https://github.com/aalekseenkov/all-in-one/actions/workflows/lint.yml)
![Ansible](https://img.shields.io/badge/ansible-2.15%2B-brightgreen?logo=ansible)
![Platform](https://img.shields.io/badge/ubuntu-24.04%20%7C%2026.04-brightgreen?logo=ubuntu)
![License](https://img.shields.io/github/license/aalekseenkov/all-in-one?color=brightgreen)

**Turn a bare Ubuntu VPS into a hardened, modular, multi-domain hosting platform in 5 minutes.**

This repository provides an Infrastructure-as-Code (IaC) blueprint built with **Ansible**, **Docker Compose v2**, and **Traefik v3**. It automates initial OS hardening, firewall rules, automatic TLS certificates, multi-domain web hosting, database TCP routing, and IP filtering.

---

## Why this project exists

Hosting multiple independent websites, databases, and internal tools on a single VPS often leads to fragile, manually configured "snowflake servers."

What started as a simple automation script for a single-purpose project evolved into a modular Infrastructure-as-Code platform. It is designed to host diverse workloads (static landing pages, flat-file CMS like Grav, and database-driven CMS like WordPress) across multiple domains from different registrars with strict network isolation and access control.

---

## Architecture overview

All services operate inside an isolated external Docker network (`proxy-net`). **Traefik v3** acts as the single edge router, handling automatic Let's Encrypt TLS termination and enforcing IP allowlists across both HTTP and TCP layers.

```mermaid
flowchart TD
    subgraph Entry[" "]
        direction LR
        Internet(["Internet Traffic"]) --> UFW["UFW Firewall<br/>Ports: 22, 80, 443, 3306"]
    end

    UFW --> Traefik["Traefik v3 Edge Router<br/>Auto TLS + HTTP/TCP Routing"]

    Traefik -->|"Open HTTP/HTTPS"| Sites["Public Websites<br/>Static / Grav / WordPress"]
    Traefik -->|"IP AllowList + BasicAuth"| Admin["Admin Interfaces<br/>Traefik / Grafana"]
    Traefik -->|"TCP AllowList :3306"| DB[("MariaDB<br/>Database")]
    Sites -.->|"proxy-net"| DB

    style Entry fill:transparent,stroke:none
```

---

## Key features

* **Security by design:**
  * two-stage OS bootstrap disabling `root` SSH login and password authentication;
  * UFW firewall configured with a strict default-deny incoming policy;
  * **dual-layer IP allowlist:** protects administrative web interfaces (HTTP middleware) and raw database ports (TCP middleware) while keeping public websites open;
  * optional automatic detection of the controller's current public IPv4 during deployment for dynamic IP workflows;
  * secrets encrypted at rest via `ansible-vault` (AES-256).
* **Multi-domain hosting engine:**
  * declaratively host unlimited websites with different root domains in a single YAML list (`custom_sites`);
  * supports static HTML, flat-file CMS (Grav), and database-backed CMS (WordPress) connected over the internal Docker network.
* **Modular feature toggles:**
  * enable or disable Traefik, MariaDB, Grafana, or diagnostic `whoami` independently via boolean flags or Ansible tags (`--tags`).
* **Production quality gate:**
  * enforced `ansible-lint` (production profile), `yamllint`, and `pre-commit` hooks via GitHub Actions.

---

## Project structure

* `bootstrap.yml` - initial VPS hardening, sudo user creation, and SSH lockdown;
* `site.yml` - main modular playbook deploying Docker, UFW, Traefik, MariaDB, Grafana, and websites;
* `inventory.ini` - target host inventory template;
* `group_vars/all/main.yml` - central configuration for domains, feature toggles, versions, and websites;
* `group_vars/all/vault.yml.example` - template for encrypted credentials;
* `templates/` - Jinja2 Docker Compose templates for each infrastructure component.

---

## Quick start guide

### 1. Configure inventory and variables

1. Edit `inventory.ini` and replace `0.0.0.0` with your VPS IP address.
2. Review `group_vars/all/main.yml` and set your `admin_user`, `base_domain`, and `acme_email`.

### 2. Set up encrypted secrets (Ansible Vault)

1. Copy the example vault file to create your local (gitignored) secrets file:
   ```bash
   cp group_vars/all/vault.yml.example group_vars/all/vault.yml
   ```
2. Generate an `htpasswd` hash string for the Traefik dashboard:
   ```bash
   htpasswd -nb admin YourStrongPassword
   ```
3. Paste the generated hash and strong database/Grafana passwords into `group_vars/all/vault.yml`, then encrypt the file:
   ```bash
   ansible-vault encrypt group_vars/all/vault.yml
   ```
   *(To edit secrets later, run `ansible-vault edit group_vars/all/vault.yml`).*

### 3. Initial server hardening (run once)

Connect to a fresh Ubuntu VPS as `root` to create your admin user, upload your SSH key, and lock down SSH:

```bash
ansible-playbook bootstrap.yml -u root --ask-pass
```

### 4. Deploy the platform

Run the main playbook to install Docker, configure UFW, and launch your stack:

```bash
ansible-playbook site.yml --ask-vault-pass
```

*(Tip: save your vault password into a gitignored `.vault_pass` file with `chmod 600 .vault_pass` and deploy non-interactively using `--vault-password-file .vault_pass`).*

---

## Adding websites

Add entries to `custom_sites` in `group_vars/all/main.yml` and run `ansible-playbook site.yml --tags sites --ask-vault-pass`:

```yaml
custom_sites:
  - name: "landing"
    domain: "example.com"
    image: "nginx:1.27-alpine"
    port: 80
    volumes:
      - "/srv/sites/landing:/usr/share/nginx/html:ro"
    enable_ip_allowlist: false
```

Traefik automatically detects the container, issues a Let's Encrypt TLS certificate, and routes HTTPS traffic to it.

---

## Roadmap

* [ ] Full observability stack: Prometheus, Node Exporter, cAdvisor, and pre-provisioned Traefik/host dashboards in Grafana.
* [ ] Automated off-site backup role for MariaDB dumps and website volumes.

## License

MIT
