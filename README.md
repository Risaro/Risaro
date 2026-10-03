# Risaro

> **Свобода без ответственности становится хаосом.
> Ответственность без свободы становится рабством.**

**DevOps / Platform Engineer · Cloud Infrastructure · AI Infrastructure · Open Source**

Инженер по инфраструктуре и backend-разработке. Проектирую и разворачиваю production-инфраструктуру с нуля: от bare-metal и сетей до Kubernetes, OpenStack, Ceph и GPU-инференса.

Работаю на стыке **DevOps, Cloud, Backend и AI Infrastructure**. Предпочитаю автоматизацию, наблюдаемость и системы, которые можно нормально эксплуатировать.

---

## What I Do

* Production infrastructure
* Cloud infrastructure на базе **OpenStack + Kolla-Ansible**
* Kubernetes и container orchestration
* Bare-metal инфраструктура
* Distributed storage и **Ceph**
* Сетевые архитектуры, 10/25GbE, routing, load balancing
* GPU-инфраструктура и AI inference
* Backend и internal services на Python
* High-load и stateful workloads
* Observability и incident response
* Infrastructure automation

---

## Cloud & Infrastructure

**OpenStack**

* OpenStack deployment и эксплуатация
* Kolla-Ansible
* Compute / Network / Storage
* Проектирование cloud-платформы с нуля

**Storage**

* Ceph
* Distributed storage
* NVMe / SSD / HDD
* RAID / HBA / JBOD
* WAL / segmented storage
* Backup и отказоустойчивость

**Bare Metal**

* Серверная архитектура
* ECC RAM
* Enterprise SSD / HDD
* Redundant PSU
* Hardware и capacity planning

---

## Kubernetes

* Kubernetes / k3s
* kubeadm
* Helm
* Argo CD
* Cilium
* Flannel
* Containerd / Docker
* Stateful workloads
* Resource management
* Autoscaling
* High availability
* Load balancing
* Troubleshooting
* Incident response

---

## Networking

* TCP/IP
* DNS
* HTTP / HTTPS
* Nginx
* Reverse proxy
* Load balancing
* Network segmentation
* Routing
* Overlay networks
* Tailscale
* Cilium
* 10GbE / 25GbE
* SFP28
* Bare-metal networking

---

## AI & GPU Infrastructure

* vLLM
* CUDA
* NVIDIA H100
* Stable Diffusion / SDXL
* RunPod
* GPU workers
* Model serving
* Queue-based workloads
* RAG
* Qdrant
* pgvector
* LLM infrastructure

Оптимизация GPU workloads, inference, очередей задач и распределённой обработки.

---

## Video Generation

Работаю с нейросетевой генерацией видео, включая **Wan 2.1**.

Разрабатывал собственный pipeline полного цикла:

`input → preprocessing → encoding → GPU processing → final output`

Оптимизировал preprocessing и encoding, сокращая накладные расходы полного pipeline и ускоряя получение конечного результата.

**Focus:** video preprocessing · encoding · GPU inference · neural video generation · performance optimization

---

## Image Generation

* Stable Diffusion
* SDXL
* Fooocus
* IP-Adapter
* YOLO
* Censor / content filtering
* GPU workers
* RunPod
* Redis-based task coordination
* Image generation orchestration

Работал над GPU/CPU workloads, блоклистами, цензурированием, очередями и масштабированием workers.

---

## Databases & Messaging

**Databases**

`PostgreSQL · ClickHouse · Redis · MongoDB · Qdrant · pgvector`

**Messaging**

`RabbitMQ · Celery · Distributed Queues · Workers`

Работал с high-load stateful-сервисами, очередями и распределённой обработкой задач.

---

## Observability

`Prometheus · Grafana · Loki`

* Metrics
* Centralized logging
* Alerting
* Performance monitoring
* Production troubleshooting

---

## Security

`Vault · TLS · mTLS · Secret Management`

* Network access control
* Firewall configuration
* Service isolation
* Secure infrastructure design

---

## Backend & Development

**Python**

`FastAPI · Django · Celery · REST API · Internal Services · Automation`

**Go**

`Network Services · Systems Programming · High-performance Components · Open Source`

**Frontend**

`React · JavaScript · Android`

---

## Open Source

### Xray-core / XDRIVE

Contributed to **Xray-core** and implemented substantial parts of the XDRIVE storage architecture.

* Local filesystem storage
* Google Drive storage backend
* Storage abstraction
* Template backend
* OAuth token management
* HTTP client
* Retry / backoff handling
* Request and object caching
* Concurrent I/O
* WAL-based segmented transfer
* Session lifecycle management
* Integration and transport tests

Google Drive backend реализован без dedicated Google Drive SDK, используя стандартный HTTP stack.

---

## Selected Experience

### Cloud Infrastructure

Building a cloud hosting platform based on **OpenStack**, including compute, networking, storage and multi-location architecture.

### Production Kubernetes

Designing and operating Kubernetes infrastructure with stateful services, databases, queues, monitoring and high-load applications.

### AI Infrastructure

Building GPU-based infrastructure for LLM, image and video generation workloads with queue-based processing and distributed workers.

### Open Source

Developing and contributing to networking and transport infrastructure in **Xray-core**, including XDRIVE storage backends and transport functionality.

---

## Technology Stack

```text
Cloud
OpenStack · Kolla-Ansible · Ceph

Containers
Kubernetes · k3s · Docker · containerd · Helm · Argo CD

Networking
TCP/IP · DNS · HTTP/HTTPS · Nginx · Cilium · Tailscale
10/25GbE · SFP28 · Load Balancing · Routing

Databases
PostgreSQL · ClickHouse · Redis · MongoDB · Qdrant · pgvector

Messaging
RabbitMQ · Celery · Distributed Workers

Observability
Prometheus · Grafana · Loki

Security
Vault · TLS · mTLS · Secrets Management

Languages
Python · Go · JavaScript

AI / GPU
CUDA · vLLM · H100 · Stable Diffusion · SDXL
RunPod · RAG · LLM Inference · Video Generation

Infrastructure
Bare Metal · ECC · NVMe · Enterprise Storage
RAID · HBA · JBOD · 10/25GbE
```

---

## Engineering Approach

* **Automation over manual operations**
* **Infrastructure as Code**
* **Observability by default**
* **Simple architectures where possible**
* **Production-first engineering**
* **Performance where it actually matters**
* **Reliability over unnecessary complexity**

Люблю строить системы с нуля, разбираться с узкими местами и доводить инфраструктуру до состояния, когда она работает предсказуемо.

---

## Current Focus

* OpenStack cloud infrastructure
* Ceph storage
* Kubernetes
* AI / GPU infrastructure
* LLM inference
* Neural image and video generation
* High-performance networking
* Open-source infrastructure
* Distributed systems

---

## Contact

* GitHub: `github.com/Risaro`
* Telegram: `@lik1sa`


> **Build infrastructure. Automate everything. Keep it running.**
