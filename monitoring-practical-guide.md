# Prometheus, Grafana & Node Exporter — Practical Training Guide

> **Ubuntu (64-bit x86) server.** Copy each block fully and paste it into the terminal, in order.
> In the AWS Security Group, allow ports **22, 3000, 9090 and 9100** from your IP only.

## 1. Prometheus Installation
Prometheus collects and stores metrics.

```bash
cat > prometheus.sh <<'SCRIPT'
#!/bin/bash
set -e
apt update -y
apt install -y wget curl tar
VERSION=$(curl -s https://api.github.com/repos/prometheus/prometheus/releases/latest | grep -m1 tag_name | cut -d '"' -f4)
VERSION=${VERSION#v}
wget -O /tmp/prometheus.tar.gz https://github.com/prometheus/prometheus/releases/download/v$VERSION/prometheus-$VERSION.linux-amd64.tar.gz
systemctl stop prometheus 2>/dev/null || true
mkdir -p /opt/monitoring/prometheus
tar -xzf /tmp/prometheus.tar.gz -C /opt/monitoring/prometheus --strip-components=1
id prometheus >/dev/null 2>&1 || useradd --no-create-home --shell /bin/false prometheus
mkdir -p /opt/monitoring/prometheus/data
cat > /opt/monitoring/prometheus/prometheus.yml <<CONF
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "node"
    static_configs:
      - targets: ["localhost:9100"]
CONF
chown -R prometheus:prometheus /opt/monitoring/prometheus
cat > /etc/systemd/system/prometheus.service <<UNIT
[Unit]
Description=Prometheus
After=network.target

[Service]
User=prometheus
ExecStart=/opt/monitoring/prometheus/prometheus --config.file=/opt/monitoring/prometheus/prometheus.yml --storage.tsdb.path=/opt/monitoring/prometheus/data
Restart=always

[Install]
WantedBy=multi-user.target
UNIT
systemctl daemon-reload
systemctl enable prometheus
systemctl restart prometheus
echo "Prometheus: $(systemctl is-active prometheus)"
SCRIPT
sudo bash prometheus.sh </dev/null
```
Open `http://<EC2-public-IP>:9090`

## 2. Grafana Installation
Grafana shows the metrics as dashboards.

```bash
cat > grafana.sh <<'SCRIPT'
#!/bin/bash
set -e
apt update -y
apt install -y wget gnupg apt-transport-https
mkdir -p /etc/apt/keyrings
wget -q -O /etc/apt/keyrings/grafana.asc https://apt.grafana.com/gpg-full.key
chmod 644 /etc/apt/keyrings/grafana.asc
rm -f /etc/apt/keyrings/grafana.gpg
echo "deb [signed-by=/etc/apt/keyrings/grafana.asc] https://apt.grafana.com stable main" > /etc/apt/sources.list.d/grafana.list
apt update -y
apt install -y grafana
systemctl daemon-reload
systemctl enable grafana-server
systemctl restart grafana-server
echo "Grafana: $(systemctl is-active grafana-server)"
SCRIPT
sudo bash grafana.sh </dev/null
```
Open `http://<EC2-public-IP>:3000`. Login: `admin` / `admin`, then set a new password.

## 3. Node Exporter Setup
Node Exporter provides the server's CPU, memory, disk and network metrics.

```bash
cat > node-exporter.sh <<'SCRIPT'
#!/bin/bash
set -e
VERSION=$(curl -s https://api.github.com/repos/prometheus/node_exporter/releases/latest | grep -m1 tag_name | cut -d '"' -f4)
VERSION=${VERSION#v}
wget -O /tmp/node_exporter.tar.gz https://github.com/prometheus/node_exporter/releases/download/v$VERSION/node_exporter-$VERSION.linux-amd64.tar.gz
systemctl stop node_exporter 2>/dev/null || true
mkdir -p /opt/monitoring/node_exporter
tar -xzf /tmp/node_exporter.tar.gz -C /opt/monitoring/node_exporter --strip-components=1
id node_exporter >/dev/null 2>&1 || useradd --no-create-home --shell /bin/false node_exporter
chown -R node_exporter:node_exporter /opt/monitoring/node_exporter
cat > /etc/systemd/system/node_exporter.service <<UNIT
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
ExecStart=/opt/monitoring/node_exporter/node_exporter
Restart=always

[Install]
WantedBy=multi-user.target
UNIT
systemctl daemon-reload
systemctl enable node_exporter
systemctl restart node_exporter
echo "Node Exporter: $(systemctl is-active node_exporter)"
SCRIPT
sudo bash node-exporter.sh </dev/null
```
Open `http://<EC2-public-IP>:9100/metrics`. In Prometheus, **Status → Target health** should show `node` as **UP**.

## 4. Connect Prometheus to Grafana
1. Go to **Connections → Data sources → Add data source**.
2. Choose **Prometheus**.
3. Enter the URL `http://localhost:9090`.
4. Click **Save & test**.

## 5. Import a Dashboard Using ID
1. Go to **Dashboards → New → Import**.
2. Enter the dashboard ID, for example `1860`.
3. Click **Load**.
4. Select the **Prometheus** data source.
5. Click **Import**.

| ID | Dashboard | Use |
| --- | --- | --- |
| `1860` | Node Exporter Full | Detailed Linux server monitoring |
| `11074` | Node Exporter Dashboard | Clean overview of servers |
| `13702` | Node Exporter Resources Overview | All servers in a single panel |

You can also import a downloaded **JSON file** from the same Import page. More dashboards: https://grafana.com/grafana/dashboards

---

### End of Lab Document
