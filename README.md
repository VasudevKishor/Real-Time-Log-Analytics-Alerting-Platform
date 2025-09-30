# Real-Time Log Analytics & Alerting Platform 

This project is a backend system designed to function as a private, self-hosted version of a tool like Datadog or Splunk.

Its primary purpose is to **collect**, **process**, and **analyze** log data in real-time.

### Core Functions:

* **Collects Data:** It ingests huge volumes of log data from various applications and servers.
* **Enables Search:** It instantly processes and indexes this data, making it searchable for engineers to debug issues and monitor system health.
* **Sends Alerts:** It automatically sends alerts when it detects specific patterns or problems, such as a sudden spike in application errors.

## Technology Stack

This project uses a modern, scalable tech stack designed for high-performance data processing.

| Component             | Technology                                      | Purpose                                       |
| --------------------- | ----------------------------------------------- | --------------------------------------------- |
| **Log Shipper** | Filebeat / Fluentd                              | Collects and forwards logs from source files. |
| **Backend Services** | Go / Python (FastAPI)                           | Handles log ingestion and user queries.       |
| **Message Queue** | Apache Kafka                                    | Acts as a durable, real-time data buffer.     |
| **Stream Processor** | Apache Flink                                    | Parses, enriches, and transforms log streams. |
| **Database / Search** | Elasticsearch                                   | Stores, indexes, and enables fast search.     |
| **Visualization** | Kibana / Grafana                                | Provides a UI for dashboards and exploration. |
| **Infrastructure** | Docker & Docker Compose                         | Manages and runs the entire application.      |
