# 🚀 Coolify Laravel Monitoring Stack (Promtail + Loki + Grafana)

A production-ready, lightweight observability and centralized logging solution tailored specifically for **Laravel** applications running on **Coolify** or standard **Docker / Docker Compose** VPS environments.

---

## 📌 Overview

Managing and viewing logs across multiple Docker containers on a VPS can be tedious. This stack automates log collection, structured parsing, and visualization for your Laravel applications without installing extra agents inside your Laravel containers.

### Key Features
- ⚡ **Zero-Agent App Setup**: Scrapes logs directly from the Docker socket (`/var/run/docker.sock`).
- 🏷️ **Coolify Native Support**: Automatically detects and extracts Coolify container labels (`coolify_app_name`, `coolify_app_id`, `coolify_project_id`).
- 🛠️ **Laravel Log Parsing**: Built-in multiline parsing for standard Laravel log format (`[YYYY-MM-DD HH:MM:SS] environment.LEVEL: message`).
- 📊 **Pre-configured Dashboards & Datasources**: Automated Grafana provisioning with Loki as the default datasource and an included Laravel dashboard (`laravel-dashboard.json`).
- 🔒 **Secure & Retentive**: Configurable retention periods (default 31 days) and customizable authentication.

---

## 🏗️ Architecture & Stack Components

| Component | Image Version | Port | Description |
| :--- | :--- | :--- | :--- |
| **Grafana** | `grafana/grafana:10.4.5` | `3000` | Analytics and interactive dashboard UI. |
| **Loki** | `grafana/loki:2.9.0` | `3100` | Log aggregation engine (like Prometheus, but for logs). |
| **Promtail** | `grafana/promtail:2.9.0` | `9080` | Log shipper agent that attaches to Docker socket and pushes logs to Loki. |

---

## 📋 Prerequisites

- A VPS running Linux (Ubuntu 20.04/22.04/24.04 recommended).
- **Docker** and **Docker Compose** installed (or **Coolify v4** installed on the VPS).
- A domain or subdomain (e.g., `grafana.yourdomain.com`) pointing to your VPS IP address if setting up SSL.

---

## ⚙️ Environment Configuration

Before deploying, create your `.env` file based on `env.example`:

```bash
cp env.example .env
```

Edit `.env` to set secure credentials and your domain URLs:

```env
# Grafana Admin Credentials
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=your_super_secret_password_here

# Grafana Domain Routing (Used by Coolify / Reverse Proxies)
GRAFANA_ROOT_URL=https://grafana.yourdomain.com
GRAFANA_DOMAIN=grafana.yourdomain.com

# Optional: Direct access URLs if exposing Loki/Promtail via reverse proxy
LOKI_ROOT_URL=https://loki.yourdomain.com
PROMTAIL_ROOT_URL=https://promtail.yourdomain.com
```

---

## 🚀 Deployment Guide on VPS

### Option A: Deployment via Coolify v4 (Recommended)

1. **Open Coolify Dashboard**: Log into your Coolify instance.
2. **Create New Service**:
   - Go to **Projects** -> Select your Project & Environment -> Click **+ New**.
   - Select **Docker Compose**.
3. **Connect Repository or Paste Compose File**:
   - Either link this GitHub repository or select **Inline Docker Compose** and paste the contents of `docker-compose.yml`.
4. **Configure Environment Variables**:
   - In the Coolify service settings, go to the **Environment Variables** tab.
   - Add `GRAFANA_ADMIN_USER`, `GRAFANA_ADMIN_PASSWORD`, `GRAFANA_ROOT_URL`, and `GRAFANA_DOMAIN`.
5. **Set Domains & SSL**:
   - Under the `grafana` service in Coolify, set the domain to `https://grafana.yourdomain.com` and enable SSL generation (Let's Encrypt).
6. **Deploy**: Click **Deploy**. Coolify will spin up Loki, Promtail, and Grafana automatically.

---

### Option B: Direct Deployment via Docker Compose CLI

If you want to run this stack manually on your VPS without Coolify:

1. **Clone the Repository**:
   ```bash
   git clone <your-repository-url> monitoring-stack
   cd monitoring-stack
   ```

2. **Set up Environment Variables**:
   ```bash
   cp env.example .env
   nano .env
   ```

3. **Start the Stack**:
   ```bash
   docker compose up -d
   ```

4. **Verify Running Services**:
   ```bash
   docker compose ps
   ```

5. **(Optional) Configure Reverse Proxy (Nginx / Caddy / Traefik)**:
   Point your reverse proxy to `http://localhost:3000` for Grafana access.

---

## 📊 Accessing & Using Grafana

1. Open your browser and navigate to `https://grafana.yourdomain.com` (or `http://YOUR_VPS_IP:3000`).
2. Log in with your configured `GRAFANA_ADMIN_USER` and `GRAFANA_ADMIN_PASSWORD`.
3. **Loki Datasource**: Pre-configured automatically!
4. **Import Laravel Dashboard**:
   - Go to **Dashboards** -> **New** -> **Import**.
   - Upload the included `laravel-dashboard.json` file or copy-paste its contents.
   - Select **Loki** as the target datasource and click **Import**.

---

## 🔎 LogQL Cheat Sheet for Laravel Logs

You can search and filter your logs in Grafana **Explore** (`/explore`) using LogQL:

- **View all logs from a specific Coolify Laravel app**:
  ```logql
  {coolify_app_name="my-laravel-app"}
  ```

- **Filter by Log Level (Error/Critical)**:
  ```logql
  {coolify_app_name="my-laravel-app", level="ERROR"}
  ```

- **Search for specific text inside exception messages**:
  ```logql
  {compose_service="laravel"} |= "Uncaught Exception"
  ```

---

## 📂 Project Structure

```text
.
├── docker-compose.yml        # Docker orchestration file for Loki, Promtail & Grafana
├── env.example               # Template for environment variables
├── promtail-config.yaml      # Promtail scrapers and Laravel multiline regex rules
├── loki-config.yaml          # Loki storage, retention limits, and server config
├── grafana-datasources.yaml  # Automated Grafana datasource provisioning config
├── laravel-dashboard.json    # Pre-built Grafana dashboard template for Laravel
└── README.md                 # Project documentation & deployment guide
```

---

## 🛡️ Maintenance & Troubleshooting

- **Check Promtail Status**:
  ```bash
  docker compose logs -f promtail
  ```
- **Permission Errors on Docker Socket**:
  Ensure Promtail volume mounts `/var/run/docker.sock:/var/run/docker.sock:ro` are read-only and accessible by the Docker daemon.
- **Log Retention**:
  Adjust `retention_period` in `loki-config.yaml` (default is `744h` / 31 days).

---

## 📄 License
MIT License. Free to use and modify for personal or commercial projects.
