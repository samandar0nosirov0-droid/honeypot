# SSH Honeypot — Cowrie + ELK Stack

A university final-year security project (6CS007 – Project and Professionalism, University of Wolverhampton). Deploys a medium-interaction SSH honeypot using Cowrie on a controlled lab network, ships all captured logs to Elasticsearch via Filebeat, and visualises attack activity in Kibana dashboards. Observed behaviour is mapped to MITRE ATT&CK tactics and techniques.

---

## Overview

The honeypot runs on Ubuntu Server and presents itself as a vulnerable SSH server running OpenSSH 6.0p1 Debian on a host named `svr04` — the banner is spoofed via Cowrie configuration to mimic an older, more attractive target. Attackers connect on port 22, are dropped into a fake interactive shell, and can browse a fabricated filesystem containing files designed to look valuable. Every credential attempt, command, file access, and session event is logged in structured JSON and forwarded to Elasticsearch for indexing and analysis.

Simulated attacks were generated with Hydra to validate the detection pipeline before exposure.

---

## Architecture

```
Attacker / Hydra (simulation)
         |
         v  port 22
  +-------------+
  |   Cowrie    |  SSH honeypot — emulates OpenSSH 6.0p1 Debian on svr04
  |             |  captures credentials, commands, sessions
  +------+------+
         |  JSON logs  (var/log/cowrie/cowrie.json)
         v
  +-------------+
  |  Filebeat   |  lightweight log shipper (chosen over Logstash — lower memory footprint)
  +------+------+
         |
         v
  +---------------+       +---------+
  | Elasticsearch | ----> |  Kibana |  dashboards, GeoIP map, MITRE ATT&CK tags
  +---------------+       +---------+
```

Filebeat was preferred over Logstash because the lab environment is resource-constrained (VirtualBox Host-Only network). Logstash offers richer processing but requires significantly more RAM.

---

## Stack

| Component     | Role                                                                  |
| ------------- | --------------------------------------------------------------------- |
| Cowrie        | SSH honeypot — emulates a shell, captures credentials and commands    |
| Filebeat      | Reads Cowrie JSON logs and ships them to Elasticsearch                |
| Elasticsearch | Stores and indexes all honeypot events                                |
| Kibana        | Visualises attack data — dashboards, timelines, GeoIP map, ATT&CK tags |
| Hydra         | Brute-force tool used to simulate SSH attacks during lab testing      |

---

## Environment

The project was built and tested in a **VirtualBox Host-Only network** — all traffic is contained within the host machine with no external internet exposure. This setup was chosen to satisfy ethical and legal constraints (UK Computer Misuse Act 1990, GDPR).

The same architecture can be deployed on a real dedicated server with an externally routable IP to capture live attack traffic. In that case, move your own SSH service to a non-standard port before starting Cowrie.

---

## Honeypot Configuration

**Host OS:** Ubuntu Server (VirtualBox VM)  
**Hostname:** `svr04`  
**Spoofed SSH banner:** `SSH-2.0-OpenSSH_6.0p1 Debian-4+deb7u2` — configured in Cowrie to mimic an older, more attractive target  
**Listening port:** Cowrie runs on 2222; iptables redirects port 22 to 2222 so Cowrie does not require root.

### Fake filesystem

The fabricated filesystem contains files intended to appear sensitive to an attacker browsing the shell:

```
/home/admin/.aws/credentials
/var/www/html/wp-config.php
/var/backups/backup.sql
```

These files are part of the Cowrie honeyfs and contain no real credentials or data.

---

## Setup

### 1. Redirect port 22 to Cowrie

```bash
sudo iptables -t nat -A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2222
```

### 2. Clone and install Cowrie

```bash
git clone https://github.com/cowrie/cowrie.git
cd cowrie
python3 -m venv cowrie-env
source cowrie-env/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
cp etc/cowrie.cfg.dist etc/cowrie.cfg
```

### 3. Configure Cowrie

In `etc/cowrie.cfg`:

```ini
[honeypot]
hostname = svr04
listen_port = 2222
ssh_version_string = SSH-2.0-OpenSSH_6.0p1 Debian-4+deb7u2
```

### 4. Start Cowrie

```bash
bin/cowrie start
```

### 5. Configure Filebeat

Edit `/etc/filebeat/filebeat.yml`:

```yaml
filebeat.inputs:
  - type: log
    enabled: true
    paths:
      - /path/to/cowrie/var/log/cowrie/cowrie.json*
    json.keys_under_root: true
    json.add_error_key: true

output.elasticsearch:
  hosts: ["localhost:9200"]
  index: "cowrie-%{+yyyy.MM.dd}"
```

```bash
sudo systemctl enable filebeat
sudo systemctl start filebeat
```

### 6. Start Elasticsearch and Kibana

```bash
sudo systemctl start elasticsearch
sudo systemctl start kibana
```

Open Kibana at `http://localhost:5601` and create an index pattern for `cowrie-*`.

---

## Captured Data

Each session produces structured JSON events covering:

- SSH login attempts with username and password in plaintext
- Session source IP address and timestamp
- All commands entered in the fake shell
- File access and download attempts against the honeyfs
- Full TTY input/output
- Session duration

---

## MITRE ATT\&CK Mapping

Observed attacker behaviour is mapped to MITRE ATT&CK tactics and techniques using custom tags applied in Kibana. Events are enriched at the Filebeat/Elasticsearch level so that each log entry carries the relevant technique ID alongside the raw Cowrie fields.

| Observed Behaviour            | Tactic               | Technique                       |
| ----------------------------- | -------------------- | ------------------------------- |
| Credential brute-force        | Credential Access    | T1110 – Brute Force             |
| Successful login              | Initial Access       | T1078 – Valid Accounts          |
| Shell command execution       | Execution            | T1059.004 – Unix Shell          |
| Browsing /home, /var, /etc    | Discovery            | T1083 – File and Directory Discovery |
| Accessing fake credential files | Collection         | T1005 – Data from Local System  |

---

## GeoIP Mapping

Kibana is configured with a GeoIP map dashboard linked to the `src_ip` field from Cowrie logs. In the VirtualBox Host-Only environment, source IPs are internal (192.168.x.x) and do not resolve to geographic locations — the dashboard functions correctly and would display attacker origin on a live internet-facing deployment.

---

## Project Structure

```
.
├── cowrie/
│   ├── etc/
│   │   └── cowrie.cfg
│   ├── honeyfs/
│   │   └── (fake filesystem files)
│   └── var/log/cowrie/
│       └── cowrie.json
├── filebeat/
│   └── filebeat.yml
└── README.md
```

---

## Ethics and Legal

This project was conducted under university supervision in a fully isolated lab environment. No real systems were targeted. The project complies with:

- UK Computer Misuse Act 1990
- UK GDPR / Data Protection Act 2018
- ACM Code of Ethics
- BCS Code of Conduct

No real credentials, personal data, or production systems were involved at any point.

---

## Security Notice

Deploy on an isolated or dedicated machine only. Do not run on any system holding sensitive data. Secure your own SSH access on a non-standard port before starting the honeypot.
