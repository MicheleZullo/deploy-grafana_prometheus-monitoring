# Deploy-Grafana_Prometheus-Monitoring

This repository provisions a production-ready, multi-container monitoring stack utilizing Grafana and Prometheus via Docker Compose. It establishes an integrated Observability infrastructure designed to collect, aggregate, and visualize real-time system metrics, providing historical data analysis and foundational infrastructure telemetry.

The architecture is built following defensive infrastructure-as-code principles, ensuring a decoupled configuration layer for seamless metrics collection and dashboard visualization.

## Key Architecture Advantages

- **Multi-Container Orchestration:** Deploys a fully networked telemetry stack using localized container encapsulation, isolating the metrics collection engine from the visualization layer.
- **Unified Telemetry Storage:** Leverages Prometheus as a time-series database engine, optimizing data ingestion, retention policies, and high-performance querying capabilities.
- **Dynamic Observability Matrix:** Integrates Grafana as the analytical visualization layer, offering declarative dashboard composition and granular system resource mapping.
- **Decoupled Configuration Management:** Separates infrastructure execution from platform configuration by externalizing service parameters within independent initialization matrices (`prometheus.ini`, `monitoring.yml`).

## Prerequisites

The monitoring environment requires Docker and the Docker Compose plugin to be active on the target host platform. Verify installation paths before execution:

```bash
docker --version
docker compose version
```

## Installation and Execution

1. Clone this repository to your localized infrastructure directory:
   ```bash
   git clone https://github.com/MicheleZullo/Deploy-Grafana_Prometheus-Monitoring
   cd Deploy-Grafana_Prometheus-Monitoring
   ```
2. Validate the host configuration files and infrastructure integrity.
3. Spin up the multi-container stack in detached mode:
   ```bash
   docker compose -f monitoring.yml up -d
   ```
4. Access the unified monitoring interface via your loopback or network address on the designated standard ports.

## Technical Infrastructure Components

The automated deployment map configures three sequential lifecycle layers:

- **Ingestion Layer:** Prometheus spins up to parse target configurations, establishing scheduling parameters to pull, parse, and commit system states into targeted time-series storage.
- **Storage and Queries:** Aggregated time-series data structures are partitioned locally, maintaining immutable metrics logs accessible via optimized PromQL endpoint interfaces.
- **Visualization Layer:** Grafana attaches to the authenticated Prometheus data source, mapping unstructured numerical records into rich, human-readable operational health dashboards.

## License

This project is licensed under the GPL-3.0 License. It is free to adapt for production orchestration environments, DevOps architecture scaling, and portfolio deployment.
