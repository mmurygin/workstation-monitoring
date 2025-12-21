# Linux Workstation Monitoring Stack

A complete monitoring solution for Linux developer workstations using Grafana, Prometheus, and Node Exporter.

## Components

- **Grafana**: Visualization and dashboarding (Port 3000)
- **Prometheus**: Time-series database and metrics collector (Port 9090)
- **Node Exporter**: Hardware and OS metrics exporter (Port 9100)

## Quick Start

1. Start the monitoring stack:
   ```bash
   docker-compose up -d
   ```

2. Access Grafana:
   - URL: http://localhost:3000
   - Username: `admin`
   - Password: `admin`
   - The dashboard "Linux Developer Workstation" will be automatically provisioned

3. Access Prometheus (optional):
   - URL: http://localhost:9090

## Dashboard Features

The pre-configured "Linux Developer Workstation" dashboard includes:

### Real-time Metrics:
- **CPU Usage**: Overall CPU utilization gauge
- **Memory Usage**: RAM usage percentage gauge
- **Disk Usage**: Root filesystem usage gauge
- **System Load Average**: 1m, 5m, and 15m load averages

### Time-series Graphs:
- **CPU Usage by Mode**: Breakdown of CPU time (user, system, iowait, etc.)
- **Memory Usage Details**: Used, available, buffers, and cached memory
- **Network Traffic**: Receive/transmit bytes for active network interfaces
- **Disk I/O Operations**: Read/write operations per second

### System Information:
- **System Uptime**: How long the system has been running
- **Running Processes**: Number of currently running processes
- **Available Disk Space**: Free space on root filesystem
- **CPU Cores**: Number of CPU cores detected

## Configuration

### Prometheus
The Prometheus configuration is located at `prometheus/prometheus.yml`. It scrapes metrics every 15 seconds from:
- Prometheus itself
- Node Exporter

### Grafana
- Datasource: Automatically provisioned Prometheus datasource
- Dashboard: Pre-configured workstation monitoring dashboard
- Data retention: Handled by Docker volumes

## Stopping the Stack

```bash
docker-compose down
```

To remove all data (volumes):
```bash
docker-compose down -v
```

## Customization

### Adding More Metrics
Edit `prometheus/prometheus.yml` to add more scrape targets.

### Modifying the Dashboard
1. Access Grafana at http://localhost:3000
2. Navigate to the "Linux Developer Workstation" dashboard
3. Click the settings icon (gear) to edit
4. Make your changes
5. Save the dashboard

### Changing Grafana Password
Modify the environment variables in `docker-compose.yml`:
```yaml
- GF_SECURITY_ADMIN_USER=your_username
- GF_SECURITY_ADMIN_PASSWORD=your_password
```

## Troubleshooting

### Node Exporter showing no data
Ensure the node-exporter container has proper permissions to access system metrics. The container needs to mount `/proc`, `/sys`, and `/` with read-only access.

### Dashboard not appearing
Check that the provisioning directories are properly mounted:
```bash
docker-compose logs grafana
```

### High resource usage
Adjust the `scrape_interval` in `prometheus/prometheus.yml` to reduce the frequency of metrics collection.

## Directory Structure

```
.
├── docker-compose.yml
├── prometheus/
│   └── prometheus.yml
└── grafana/
    └── provisioning/
        ├── datasources/
        │   └── prometheus.yml
        └── dashboards/
            ├── dashboard.yml
            └── linux-workstation.json
```
