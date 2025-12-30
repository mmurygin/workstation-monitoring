# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Docker-based Linux workstation monitoring stack using Prometheus, Grafana, Node Exporter, and Process Exporter. The entire system is orchestrated via docker-compose with provisioned configurations.

## Common Commands

### Starting and Stopping
```bash
# Start the monitoring stack
docker-compose up -d

# Stop the stack
docker-compose down

# Stop and remove all data (volumes)
docker-compose down -v
```

### Viewing Logs
```bash
# View logs for all services
docker-compose logs

# View logs for specific service
docker-compose logs grafana
docker-compose logs prometheus
docker-compose logs node-exporter
docker-compose logs process-exporter
```

### Accessing Services
- Grafana: http://localhost:3000 (admin/admin)
- Prometheus: http://localhost:9090
- Node Exporter metrics: http://localhost:9100/metrics
- Process Exporter metrics: http://localhost:9256/metrics

## Architecture

### Component Communication
The monitoring stack uses a Docker bridge network (`monitoring`) where:
1. **Prometheus** scrapes metrics every 15s from:
   - node-exporter (port 9100) - system metrics (CPU, memory, disk, network)
   - process-exporter (port 9256) - process-level metrics
   - prometheus itself (port 9090) - internal metrics
2. **Grafana** connects to Prometheus via `http://prometheus:9090` (Docker network)
3. **Exporters** access host system via read-only volume mounts:
   - `/proc:/host/proc:ro` - process information
   - `/sys:/host/sys:ro` - system information
   - `/:/rootfs:ro` - filesystem information

### Configuration Files

**Prometheus** (`prometheus/prometheus.yml`):
- Defines scrape targets and intervals
- External label: `monitor: 'dev-workstation'`
- Add new scrape jobs here when adding exporters

**Process Exporter** (`process-exporter/config.yml`):
- Configures which processes to track
- Current config tracks all processes by command name

**Grafana Provisioning**:
- `grafana/provisioning/datasources/prometheus.yml` - Auto-provisions Prometheus datasource with UID `prometheus`
- `grafana/provisioning/dashboards/dashboard.yml` - Auto-provisions dashboard provider
- `grafana/provisioning/dashboards/linux-workstation.json` - The main dashboard definition

### Data Persistence
Two Docker volumes persist data across container restarts:
- `prometheus_data` - Time-series metrics data
- `grafana_data` - Grafana settings, dashboards, users

## Modifying Dashboards

When editing the Grafana dashboard:
1. Make changes in Grafana UI (http://localhost:3000)
2. Export the dashboard JSON (Share → Export → Save to file)
3. Replace `grafana/provisioning/dashboards/linux-workstation.json`
4. The dashboard uses the provisioned Prometheus datasource UID: `prometheus`

## Adding New Exporters

To add a new exporter:
1. Add service definition to `docker-compose.yml` in the `monitoring` network
2. Add scrape config to `prometheus/prometheus.yml`
3. Restart: `docker-compose up -d`
