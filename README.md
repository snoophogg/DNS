# DNS Ad Blocking & Parental Controls Stack

Docker Compose stack providing DNS-based ad blocking, parental controls, and query monitoring — enforced both at home and on the child's phone via WireGuard VPN.

## Services

| Container | IP | Port(s) | Purpose |
|---|---|---|---|
| Unbound | 172.20.0.2 | — | Recursive DNS resolver (no upstream dependency) |
| AdGuard Home | 172.20.0.3 | `:8080`, `:53` | Ad blocking, parental controls, query log |
| wg-easy | 172.20.0.4 | `:51821`, `:51820/udp` | WireGuard VPN management |
| adguard-exporter | 172.20.0.5 | `:9617` | Prometheus metrics exporter |
| Prometheus | 172.20.0.6 | `:9090` | Metrics storage (90-day retention) |
| Grafana | 172.20.0.7 | `:3001` | Dashboards |

## Prerequisites

- Docker + Docker Compose
- Port `51820/udp` forwarded on your router to this machine
- A static LAN IP on this machine, or DHCP reservation
- A DDNS hostname pointing at your public IP (e.g. [DuckDNS](https://www.duckdns.org))

## Setup

### 1. Configure secrets

```bash
cp .env.example .env
# edit .env with your values
```

| Variable | Description |
|---|---|
| `WG_HOST` | Your public IP or DDNS hostname (e.g. `home.duckdns.org`) |
| `WG_ADMIN_PASSWORD` | wg-easy web UI password hash (see below) |
| `ADGUARD_USERNAME` | AdGuard admin username (set during wizard) |
| `ADGUARD_PASSWORD` | AdGuard admin password (set during wizard) |
| `GRAFANA_USER` | Grafana admin username |
| `GRAFANA_PASSWORD` | Grafana admin password |

#### Generating the WireGuard password hash

wg-easy requires a bcrypt hash, not a plaintext password. Generate one with:

```bash
docker run --rm -it ghcr.io/wg-easy/wg-easy wgpw 'yourpassword'
# output: $2a$12$xxxxx...
```

Before pasting the hash into `.env`, **replace every `$` with `$$`** — docker-compose uses `$` for variable interpolation and will silently strip unescaped ones:

```
# hash output:  $2a$12$abc$def
# in .env:     $$2a$$12$$abc$$def
```

### 2. Fix port 53 conflict (Linux only)

On Ubuntu/Debian, `systemd-resolved` holds port 53. Free it:

```bash
# Disable the stub listener
sudo sed -i '/^\[Resolve\]/a DNSStubListener=no' /etc/systemd/resolved.conf

# Point resolv.conf at the full resolver
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf

sudo systemctl restart systemd-resolved
```

Then update `docker-compose.yml` to bind port 53 to `0.0.0.0` instead of the LAN IP:

```yaml
ports:
  - "53:53/udp"
  - "53:53/tcp"
```

Alternatively, leave the current `192.168.23.45:53` binding and skip this step — DNS will still work for all LAN devices and VPN clients.

### 3. Start the stack

```bash
docker compose up -d
```

### 4. AdGuard first-run wizard

Open `http://localhost:3000` and complete the wizard.

- **Upstream DNS server:** `172.20.0.2:53` (Unbound)
- **Admin username/password:** must match `ADGUARD_USERNAME` / `ADGUARD_PASSWORD` in `.env`

After the wizard completes the UI moves to `http://localhost:8080`.

### 5. Restart the exporter

The exporter needs the credentials you just set:

```bash
docker compose restart adguard-exporter
```

### 6. Point your router's DNS at this machine

In your router's DHCP settings, set the DNS server to this machine's LAN IP (`192.168.23.45`). All home devices will then use AdGuard Home automatically.

---

## Parental Controls (AdGuard Home)

1. **Settings → DNS settings** — confirm upstream is `172.20.0.2:53`
2. **Filters → DNS blocklists** — recommended lists:
   - OISD Big (`https://big.oisd.nl`)
   - Steven Black Unified (`https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts`)
   - HaGeZi Multi PRO (`https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/pro.txt`)
3. **Settings → Clients → Add client**
   - Enter the child's device IP (set a DHCP reservation on your router first)
   - Enable **Parental control** and **Safe search**
   - Optionally set a schedule (e.g. block all DNS after 9pm)

---

## VPN — Away from Home (wg-easy)

Open `http://localhost:51821` and create a new client for the child's phone.

Download the QR code and scan it in the **WireGuard** app (iOS/Android).

On the child's phone, set the WireGuard tunnel to **On-Demand** (iOS: Settings → VPN → On Demand) so it connects automatically on any network. All DNS will route through AdGuard Home regardless of location.

---

## Grafana Dashboards

Open `http://localhost:3001` (default credentials from `.env`).

Import the **AdGuard Home** dashboard:

1. **Dashboards → Import**
2. Enter ID `13946`
3. Select the **Prometheus** data source
4. Click **Import**

Metrics are scraped every 30 seconds. Prometheus retains 90 days of history.

---

## Directory Structure

```
.
├── docker-compose.yml
├── .env.example                  # copy to .env and fill in values
├── .gitignore
├── prometheus/
│   └── prometheus.yml
├── unbound/
│   └── unbound.conf
└── grafana/
    └── provisioning/
        ├── datasources/
        │   └── prometheus.yml    # auto-registers Prometheus on startup
        └── dashboards/
            └── dashboards.yml
```

Runtime data (`adguard/`, `wireguard/`) and Docker volumes (`prometheus_data`, `grafana_data`) are excluded from git.

---

## Useful Commands

```bash
# View logs for a specific service
docker compose logs -f adguardhome

# Restart a single service
docker compose restart adguard-exporter

# Pull latest images and recreate
docker compose pull && docker compose up -d

# Stop everything
docker compose down

# Stop and delete all data (destructive)
docker compose down -v
```
