<div align="center">
  <img src="assets/banner.svg" alt="Opsvex — Technology & Intelligent Services" width="100%"/>
</div>

<br/>

<div align="center">

[![Website](https://img.shields.io/badge/opsvex.com-0F172A?style=flat-square&logo=googlechrome&logoColor=06B6D4)](https://opsvex.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/company/opsvex)
[![Email](https://img.shields.io/badge/hola%40opsvex.com-0F172A?style=flat-square&logo=gmail&logoColor=06B6D4)](mailto:hola@opsvex.com)
[![Discovery Call](https://img.shields.io/badge/Book_a_call-22C55E?style=flat-square&logo=googlecalendar&logoColor=white)](https://calendly.com/opsvex/discovery)

</div>

---

## About Opsvex

> **We keep your operations running.** Opsvex is a technology firm specialized in operational continuity, intelligent monitoring, IoT telemetry, and cloud infrastructure for companies that cannot afford downtime.

We are not a dev shop. We are your **external operations team** — combining deep cloud expertise, IoT hardware knowledge, and production-grade observability to give you complete visibility and resilience across your entire stack.

**Stack:** AWS · GCP · Golang · Python · Kubernetes · Grafana · Prometheus · MQTT · Terraform · OpenTelemetry

---

## Services

<details>
<summary><strong>☁️ &nbsp;Cloud Platform & Operations</strong></summary>
<br/>

High-availability architecture on AWS/GCP. We design, deploy, and operate your cloud infrastructure — including Kubernetes clusters, serverless functions, CI/CD pipelines, and full IaC with Terraform. Continuous cost optimization (FinOps) included.

**From USD 2,000 / project**

</details>

<details>
<summary><strong>📡 &nbsp;IoT & Intelligent Telemetry</strong> &nbsp;<code>[ Key Differentiator ]</code></summary>
<br/>

End-to-end IoT: from firmware and edge gateways to cloud pipelines and real-time dashboards. We connect industrial equipment, fleets, and distributed assets to your operations center. Includes MQTT brokers, AWS IoT Core, edge computing, and intelligent alerting.

**From USD 8,000 / project**

</details>

<details>
<summary><strong>📊 &nbsp;Observability & Monitoring</strong></summary>
<br/>

Full-stack visibility: metrics, logs, and distributed traces in one unified platform. We deploy production-grade Grafana + Prometheus stacks, configure SLA/SLO dashboards, set up anomaly detection, and run incident response workflows.

**From USD 1,500 / project**

</details>

<details>
<summary><strong>🔗 &nbsp;System Integration</strong></summary>
<br/>

We connect what today is disconnected: ERPs, CRMs, REST/GraphQL/gRPC APIs, event streaming (Kafka/RabbitMQ), and legacy systems. Includes LATAM-specific connectors and workflow automation.

**From USD 1,500 / project**

</details>

<details>
<summary><strong>🛡️ &nbsp;24/7 Managed Services</strong></summary>
<br/>

Your external operations team. Proactive monitoring, incident response, cloud administration, preventive maintenance, and monthly reporting. We own your infrastructure availability so you can focus on your business.

**From USD 800 / month**

</details>

<details>
<summary><strong>🧠 &nbsp;Development & Architecture</strong></summary>
<br/>

Cloud-native software with reliability built in from day one. High-performance APIs, SaaS platforms, MVPs, and mission-critical systems using Go, Python, and Java with microservices architecture and security by design.

**From USD 4,000 / project**

</details>

---

## Technology Stack

### Cloud & Infrastructure
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=FF9900)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

### Backend
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)

### IoT & Edge
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)
![AWS IoT](https://img.shields.io/badge/AWS_IoT-FF9900?style=flat-square&logo=amazonaws&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Edge_Computing-A22846?style=flat-square&logo=raspberrypi&logoColor=white)

### Observability
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white)
![Jaeger](https://img.shields.io/badge/Jaeger-60D0E4?style=flat-square&logo=jaeger&logoColor=white)

### Frontend
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

---

## Architecture — How We Think

```mermaid
graph TB
    subgraph EDGE ["🔌  Edge Layer"]
        direction LR
        S1[fa:fa-microchip Sensor / Device]
        S2[fa:fa-industry Industrial Equipment]
        GW[MQTT Gateway]
        S1 --> GW
        S2 --> GW
    end

    subgraph CLOUD ["☁️  Cloud Operations — AWS / GCP"]
        direction TB
        IOT[IoT Core / Message Broker]
        PIPE[Streaming Pipeline\nKafka / Kinesis]
        TSDB[(Time-Series DB\nInfluxDB / Timestream)]
        APP[Application Layer\nGolang / Python APIs]
        DB[(PostgreSQL / Redis)]

        GW --> IOT
        IOT --> PIPE
        PIPE --> TSDB
        PIPE --> APP
        APP --- DB
    end

    subgraph OBS ["📊  Observability Stack"]
        direction LR
        PROM[Prometheus]
        GRAF[Grafana\nDashboards]
        AM[Alertmanager]
        OT[OpenTelemetry\nCollector]
        JAEGER[Jaeger\nTracing]

        OT --> PROM
        OT --> JAEGER
        PROM --> GRAF
        PROM --> AM
    end

    subgraph CLIENT ["👥  Client Layer"]
        DASH[Executive Dashboard]
        NOTIF[PagerDuty / Slack\nNotifications]
        API_CLIENT[Client APIs]
    end

    CLOUD -.->|metrics / traces| OBS
    GRAF --> DASH
    AM  --> NOTIF
    APP --> API_CLIENT
```

---

## Open Source Projects

| Repository | Description | Stack |
|------------|-------------|-------|
| [**opsvex-stack**](https://github.com/opsvex/opsvex-stack) | Production-ready monitoring stack: Prometheus + Grafana + Alertmanager + Node Exporter. Deploy in one command. | ![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Terraform](https://img.shields.io/badge/-Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) |
| [**opsvex-iot-edge**](https://github.com/opsvex/opsvex-iot-edge) | IoT edge data gateway: MQTT broker + InfluxDB + Grafana + device simulator. Plug and play for industrial IoT. | ![MQTT](https://img.shields.io/badge/-MQTT-660066?style=flat-square) ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| [**opsvex-uptime**](https://github.com/opsvex/opsvex-uptime) | Lightweight HTTP/TCP uptime monitor with status page. Self-hosted, no external dependencies. | ![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white) |

---

## How We Work

```
01 · Free Technical Audit  →  02 · Solution Design  →  03 · Contract & Kickoff
         (1-2 days)                  (2-3 days)               (Day 1)

04 · 2-Week Sprints + Demo  →  05 · Deploy + Observability  →  06 · Continuous Ops
      (Full visibility)              (From day one)              (Retainer / SLA)
```

**No black boxes. No surprises. SLAs written into every contract.**

---

## Get in Touch

<div align="center">

| Channel | |
|---------|--|
| ✉️  **Email** | [hola@opsvex.com](mailto:hola@opsvex.com) |
| 📅  **Discovery Call (30 min)** | [calendly.com/opsvex/discovery](https://calendly.com/opsvex/discovery) |
| 💼  **LinkedIn** | [linkedin.com/company/opsvex](https://linkedin.com/company/opsvex) |
| 🌐  **Website** | [opsvex.com](https://opsvex.com) |

**We respond within 4 business hours.**

</div>

---

<div align="center">
  <sub>© 2026 Opsvex Technology · Latin America & Spain · Technology & Intelligent Services</sub>
</div>
