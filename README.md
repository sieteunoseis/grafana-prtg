# PRTG Datasource for Grafana

A Grafana datasource plugin for [PRTG Network Monitor](https://www.paessler.com/prtg).

This is a fork of the [maxmarkusprogram-prtg-datasource](https://github.com/maxmarkusprogram/grafana-prtg) plugin with custom modifications for OHSU TUCE infrastructure monitoring.

## Features

- Query PRTG sensors, devices, and groups
- Support for metrics, annotations, and alerting
- Backend datasource with Go plugin
- Compatible with Grafana 10.4.0+

## Requirements

- Grafana 10.4.0 or later
- PRTG Network Monitor with API access
- PRTG API user credentials (username and passhash)

## Installation

### Manual Installation

1. Download the latest release
2. Extract to your Grafana plugins directory (e.g., `/var/lib/grafana/plugins/`)
3. Restart Grafana

### Docker

Mount the plugin directory in your Grafana container:

```yaml
volumes:
  - ./plugins/maxmarkusprogram-prtg-datasource:/var/lib/grafana/plugins/maxmarkusprogram-prtg-datasource
```

## Configuration

1. Navigate to **Configuration > Data Sources** in Grafana
2. Click **Add data source**
3. Search for "PRTG" and select it
4. Configure the connection settings:
   - **URL**: Your PRTG server URL (e.g., `https://prtg.example.com`)
   - **Username**: PRTG API username
   - **Passhash**: PRTG API passhash (found in PRTG user settings)

## Building from Source

### Prerequisites

- Node.js 18+
- Go 1.21+
- Mage (Go build tool)

### Build Steps

```bash
# Install frontend dependencies
npm install

# Build frontend
npm run build

# Build backend
mage -v build:linux
```

## Usage

### Metrics Query

Select sensors, channels, and time ranges to visualize PRTG data in Grafana panels.

### Annotations

Use PRTG sensor states and messages as annotations on your dashboards.

### Alerting

Configure Grafana alerts based on PRTG sensor data.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.

## License

Apache License 2.0 - See [LICENSE](LICENSE) for details.

## Credits

- Original plugin by [Mustafa Ozdemir](https://github.com/maxmarkusprogram)
- Fork maintained by [sieteunoseis](https://github.com/sieteunoseis)
