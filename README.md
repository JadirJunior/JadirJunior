<div align="center">

# Jadir Junior

### Backend Engineer · IoT Systems · Distributed Architecture

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/jadir-junior)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black)](https://leetcode.com/JadirJunior)

</div>

---

## About

Backend engineer focused on distributed systems and IoT platforms. Currently architecting **SimpIoT** — a multi-tenant, event-driven platform for large-scale IoT device management — applying DDD, EDA, Kafka-based messaging, and custom MQTT brokering to deliver high-availability, real-time telemetry pipelines.

---

## 🚀 Featured Project — SimpIoT

> **Sensor Integration and Monitoring Platform for Internet of Things**  
> A production-grade, multi-tenant IoT management platform built for high availability and horizontal scalability.

**What it does:** Centralizes the orchestration, monitoring, and management of IoT ecosystems. Acts as a hardware-agnostic middleware layer, integrating heterogeneous devices through standardized protocols and delivering real-time telemetry to dynamic dashboards and rule-based alert systems.

**Architecture highlights:**

- **Multi-tenant isolation** — Full logical segregation of data, devices, and identities by organization key
- **Hierarchical RBAC** — Three-tier governance model (System Admin → Tenant Manager → Scenario Manager)
- **Event-Driven + DDD** — Domain-Driven Design organizing bounded contexts; Event-Driven Architecture for asynchronous data pipelines
- **Custom MQTT Broker** — Proprietary broker with dynamic auth aligned to the multi-tenant model, supporting `gateway`, `node`, and `self` device topologies (LoRa, Zigbee, ESP-Now)
- **Kafka Backbone** — Decoupled event transport across Ingestion, Automation, Delivery, and Rules services
- **BullMQ Scheduler** — Temporal job orchestration (command scheduling, batch persistence, DLQ with exponential retry)
- **PostgreSQL with table partitioning** — Time-based partitioning on the `Measure` table for query performance at scale
- **Observability Stack** — Prometheus metrics per service + Grafana dashboards + Loki structured log aggregation

**Async service pipeline:**

```
Device → MQTT Broker → [Ingestion] → Kafka → [Automation] → BullMQ → PostgreSQL
                                           → [Rules Engine] → Alerts / Webhooks
                                           → [Delivery] → Commands back to Device
```

**Stack:**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apache-kafka&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-3C5280?style=flat-square&logo=mqtt&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![BullMQ](https://img.shields.io/badge/BullMQ-FF4500?style=flat-square&logo=bull&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

---

## 🛠 Technology Stack

**Languages**

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=c-sharp&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)

**Backend & Runtime**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-005571?style=flat-square&logo=postman&logoColor=white)

**Messaging & Event Streaming**

![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apache-kafka&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-3C5280?style=flat-square&logo=mqtt&logoColor=white)
![BullMQ](https://img.shields.io/badge/BullMQ-FF4500?style=flat-square)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**Databases**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-00758F?style=flat-square&logo=mysql&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white)

**Observability**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Loki](https://img.shields.io/badge/Loki-F5A623?style=flat-square&logo=grafana&logoColor=white)

**Architecture & Patterns**

```
Domain-Driven Design (DDD)   ·   Event-Driven Architecture (EDA)
Multi-Tenant SaaS            ·   RBAC with hierarchical governance
Horizontal Scalability       ·   Dead Letter Queue (DLQ) strategies
Pub/Sub Messaging            ·   Table Partitioning for time-series data
```

---

## 📊 GitHub Stats

<div align="center">

![Jadir Junior Stats](https://github-readme-stats.vercel.app/api?username=JadirJunior&show_icons=true&theme=radical&hide_border=true&rank_icon=github)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=JadirJunior&theme=radical&hide_border=true&layout=compact)

</div>

---

## 💻 LeetCode

<div align="center">

[![LeetCode Stats](https://leetcard.jacoblin.cool/JadirJunior?theme=dark&font=Roboto&ext=heatmap)](https://leetcode.com/JadirJunior)

</div>

---

<div align="center">

*Building reliable systems, one event at a time.*

</div>
