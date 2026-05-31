 SSH Honeypot — Cowrie + ELK Stack

A university security project deploying an SSH honeypot on port 22 using Cowrie for attack emulation and the ELK stack (Elasticsearch, Kibana, Filebeat) for log collection and visualization.

---

## Overview

The honeypot listens on the standard SSH port 22, captures attacker behavior — credentials, commands, session activity — and ships all logs to Elasticsearch via Filebeat for analysis in Kibana.

---

## Architecture

```
Attacker
   |
   v  port 22
+---------+
|  Cowrie |  <- SSH honeypot, emulates shell, captures credentials and commands
+----+----+
     |  JSON logs
     v
+----------+
| Filebeat |  <- lightweight log shipper (used instead of Logstash)
+----+-----+
     |
     v
+---------------+     +---------+
| Elasticsearch | --> |  Kibana |  <- dashboards and analysis
+---------------+     +---------+
```

Filebeat was chosen over Logstash because it is lightweight and better suited for resource-constrained lab environments. Logstash provides more processing power but requires significantly more memory.

---

## Stack

| Component     | Role                                                              |
|---------------|-------------------------------------------------------------------|
| Cowrie        | SSH honeypot, emulates a vulnerable shell on port 22              |
| Filebeat      | Reads Cowrie JSON logs and ships them to Elasticsearch            |
| Elasticsearch | Stores and indexes all honeypot events                            |
| Kibana        | Visualizes attack data — IPs, commands, geolocation, timelines    |

---

## Prerequisites

- Linux server (Ubuntu 20.04 or later recommended)
- Python 3.8+
- Docker and Docker Compose (optional)
- Port 22 available — move your real SSH to another port before deployment

---

## Setup

### 1. Move your real SSH to a different port

Edit `/etc/ssh/sshd_config`:

```
Port 2222
```

Then restart:

```bash
sudo systemctl restart sshd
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

### 3. Configure Cowrie to listen on port 22

In `etc/cowrie.cfg`:

```ini
[honeypot]
listen_port = 2222
```

Redirect traffic from port 22 to 2222 so Cowrie runs without root privileges:

```bash
sudo iptables -t nat -A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2222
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

Start Filebeat:

```bash
sudo systemctl enable filebeat
sudo systemctl start filebeat
```

### 6. Start Elasticsearch and Kibana

```bash
docker-compose up -d
```

Or start natively:

```bash
sudo systemctl start elasticsearch
sudo systemctl start kibana
```

Open Kibana at `http://localhost:5601` and create an index pattern for `cowrie-*`.

---

## Captured Data

Cowrie logs the following per session:

- SSH login attempts with username and password
- Successful logins and subsequent shell activity
- All commands entered by the attacker
- File download and upload attempts
- Session duration and source IP address
- Full TTY input and output

---

## Project Structure

```
.
├── cowrie/
│   ├── etc/
│   │   └── cowrie.cfg
│   └── var/log/cowrie/
├── filebeat/
│   └── filebeat.yml
├── docker-compose.yml
└── README.md
```

---

## Security Notice

This project is intended for educational and research purposes only. Deploy on an isolated or dedicated machine. Do not run on any system that holds sensitive data. Ensure your own SSH access is secured on a non-standard port before starting the honeypot.
