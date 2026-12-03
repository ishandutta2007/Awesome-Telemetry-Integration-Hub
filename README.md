# Awesome-Telemetry-Integration-Hub

# Top Telemetry Integration Hub Tools Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Observability Data Pipelines, Log/Metric/Trace Collectors, Out-of-the-Box Connectors, Telemetry Routing & Webhook Automation*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Telemetry Integration Hubs**. These platforms aggregate, parse, enrich, filter, and route logs, metrics, traces, and operational events across hundreds of cloud services, databases, containers, and SaaS applications.

**Examples** include Datadog Integrations Hub, Workato, Tray.io, Zapier, Cribl, Vector, Fluentd, OpenTelemetry, Grafana Plugins, and New Relic Instant Observability (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for vendor-neutral telemetry collectors, high-throughput observability pipelines, plugin ecosystems, eBPF auto-collectors, and event-driven automation bridges — ideal for SREs, observability engineers, platform architects, and DevOps teams building unified telemetry hubs.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog Integrations Hub](https://datadoghq.com)**  
  Turnkey integration ecosystem offering 850+ out-of-the-box connectors for cloud providers, databases, containers, and SaaS tools with pre-built dashboards and monitors.

- **[Cribl Stream (Cribl Cloud)](https://cribl.io)**  
  Enterprise observability pipeline and telemetry routing hub that collects, reduces, enriches, and routes machine data across any source and destination.

- **[New Relic Instant Observability](https://newrelic.com)**  
  Curated ecosystem of 700+ quickstart telemetry integrations, pre-built dashboards, and alert policies for instant full-stack visibility.

- **[Grafana Cloud Integrations & Plugins](https://grafana.com)**  
  Extensive plugin marketplace and turnkey integration hub connecting 150+ data sources, exporters, and pre-configured observability dashboards.

- **[Workato](https://workato.com)**  
  Enterprise automation and integration platform (iPaaS) connecting operational alerts, telemetry webhooks, ticketing systems, and incident response workflows.

- **[Tray.ai (formerly Tray.io)](https://tray.ai)**  
  Low-code enterprise integration and automation platform enabling teams to orchestrate telemetry events, API webhooks, and cross-platform operational data.

- **[Zapier](https://zapier.com)**  
  No-code workflow automation hub connecting thousands of cloud apps, monitoring alerts, status webhooks, and notification channels.

- **[Mezmo (Telemetry Pipeline)](https://mezmo.com)**  
  Cloud observability data pipeline platform designed to profile, filter, transform, and route high-volume log and metric streams in real time.

- **[Edge Delta](https://edgedelta.com)**  
  Distributed telemetry pipeline platform that processes, aggregates, and routes observability data directly at the edge before indexing.

- **[Chronosphere Telemetry Pipeline (Calyptia)](https://chronosphere.io)**  
  Managed enterprise telemetry pipeline solution built on Fluent Bit to centralize, transform, and route metrics, logs, and traces at scale.


## Open-Source GitHub Projects

- **[OpenTelemetry Collector (Contrib)](https://github.com)**  
  Vendor-neutral CNCF telemetry hub providing hundreds of community receivers, processors, exporters, and connectors for metrics, logs, and traces.

- **[Vector](https://github.com)**  
  Ultra-fast, memory-safe observability data pipeline written in Rust for collecting, transforming, and routing logs and metrics across dozens of sources and sinks.

- **[Fluentd](https://github.com)**  
  CNCF graduated unified logging layer featuring 500+ community plugins to decouple telemetry data sources from backend storage and analytics engines.

- **[Fluent Bit](https://github.com)**  
  Lightweight, high-performance log, metric, and trace processor and forwarder written in C with 100+ built-in input, filter, and output plugins.

- **[Grafana Alloy](https://github.com)**  
  Open-source OpenTelemetry Collector distribution with built-in Prometheus pipelines, native support for Pyroscope/Loki/Tempo, and programmable components.

- **[Telegraf](https://github.com)**  
  Plugin-driven open-source server agent offering 300+ input, processor, aggregator, and output plugins for collecting system, database, and IoT telemetry.

- **[Logstash](https://github.com)**  
  Server-side open-source data processing pipeline with 200+ plugins that ingests telemetry from multiple sources simultaneously, transforms it, and ships it downstream.

- **[Prometheus Exporters Ecosystem](https://github.com)**  
  Standardized collection of hundreds of official and community exporters exposing telemetry from hardware, kernels, databases, message queues, and cloud APIs.

- **[Grafana Plugins Ecosystem](https://github.com)**  
  Extensible open-source visualization and data-source plugin hub connecting SQL, time-series, tracing, logging, and SaaS APIs into unified dashboards.

- **[Beats (Filebeat, Metricbeat, Packetbeat)](https://github.com)**  
  Family of lightweight, single-purpose open-source data shippers designed to forward logs, system metrics, network packets, and audit events to central hubs.

- **[Apache NiFi](https://github.com)**  
  Enterprise-grade visual dataflow and telemetry routing hub offering 300+ processors, backpressure control, schema conversion, and end-to-end data provenance.

- **[Benthos / Redpanda Connect](https://github.com)**  
  Declarative, stateless stream processor and integration hub with dozens of connectors for parsing, enriching, and routing high-throughput telemetry streams.

- **[Tremor](https://github.com)**  
  Early-stage/open-source event processing engine built in Rust for unstructured telemetry filtering, rate-limiting, and traffic shaping in observability pipelines.

- **[Grafana Beyla](https://github.com)**  
  Zero-code eBPF auto-instrumentation collector that automatically captures HTTP/gRPC RED metrics and distributed traces without modifying application source code.

- **[Netdata](https://github.com)**  
  Real-time, zero-configuration telemetry collector featuring 800+ auto-discovered integrations for OS kernels, containers, databases, and web servers.

- **[Graylog (Pipelines & Extractors)](https://github.com)**  
  Centralized open-source log management hub supporting GELF, Syslog, Beats, and custom processing pipelines for normalizing multi-source telemetry.

- **[n8n](https://github.com)**  
  Fair-code/open-source workflow automation hub with 400+ app nodes used to bridge observability webhook alerts into Slack, PagerDuty, Jira, and incident tools.

- **[Activepieces](https://github.com)**  
  Open-source workflow automation and integration hub providing extensible TypeScript connectors for routing operational webhooks and telemetry alerts.

- **[Keep](https://github.com)**  
  Open-source alert management and AIOps platform acting as a central integration hub to deduplicate, correlate, and route alerts across 50+ monitoring tools.

- **[OpenLineage](https://github.com)**  
  Open standard and integration ecosystem for collecting, correlating, and routing metadata and operational telemetry across data pipelines and orchestrators.

### Additional Strong Open-Source Options

- **[OpenObserve](https://github.com)** for a high-compression, Rust-based observability backend with native OpenTelemetry, Fluent Bit, and Vector ingestion.
- **[SigNoz](https://github.com)** for an OpenTelemetry-native APM and observability platform unifying logs, metrics, and traces out of the box.
- **[Apache Kafka](https://github.com)** for serving as a durable, high-throughput distributed telemetry message bus decoupling collectors from analytics backends.
- **[Cilium Hubble](https://github.com)** for eBPF-powered Kubernetes network and service telemetry visibility exported natively to Prometheus and OpenTelemetry.
- **[CloudQuery](https://github.com)** for syncing cloud infrastructure and SaaS telemetry APIs into normalized SQL and analytical destinations.

**Frameworks for building custom systems**: Combine **OpenTelemetry Collector** or **Vector** (multi-protocol telemetry collection & routing), **Fluent Bit** (lightweight edge log/metric forwarding), **Apache Kafka** (durable buffering bus), and **Keep + n8n** (alert correlation & incident automation) for a complete open-source Telemetry Integration Hub.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Telemetry pipelines frequently ingest sensitive operational data, IP addresses, user identifiers, and credentials; ensure PII scrubbing/redaction rules and compliance with GDPR, HIPAA, SOC 2, and PCI-DSS.
