# Google Cloud Dedicated (GCD) & Cloud de Confiance (S3NS) - Available Services Reference

Google Cloud Dedicated in Germany (`u-germany-northeast1`) and Cloud de Confiance by S3NS in France (`u-france-east1`) are sovereign cloud offerings that provide a subset of Google Cloud services in dedicated, regionally constrained environments. Not all Google Cloud services are available — only the services listed below are supported.

## Available API Services

The following services have confirmed documentation and API availability in the sovereign cloud regions:

<!-- AUTO-SYNC:AVAILABLE-API-SERVICES:START -->
- Access Context Manager
- Access Transparency
- Agent Platform (Gemini Enterprise Agent Platform)
- API Discovery Service
- API Keys
- Artifact Registry
- BigLake
- BigQuery
- BigQuery Data Policy
- BigQuery ML
- BigQuery Reservation
- BigQuery Storage
- Bigtable
- Cloud Armor
- Cloud Asset Inventory
- Cloud Audit Logs
- Cloud Billing
- Cloud Build
- Cloud DNS
- Cloud External Key Manager (EKM)
- Cloud GPUs
- Cloud Interconnect
- Cloud KMS
- Cloud Load Balancing
- Cloud Logging
- Cloud Monitoring
- Cloud NAT
- Cloud NGFW
- Cloud Quotas
- Cloud Router
- Cloud Run
- Cloud SQL
- Cloud Storage
- Cloud VPN
- Compute Engine
- Container-Optimized OS
- Filestore
- Gemini platform
- Google Cloud CLI (gcloud SDK)
- Google Kubernetes Engine (GKE)
- Hyperdisk
- IAM
- Managed Airflow (Cloud Composer 3)
- Managed Service for Apache Spark (Dataproc)
- Network Service Tiers
- Organization Policy
- Private Service Connect
- Pub/Sub
- Resource Manager
- Secret Manager
- Service Account Credentials
- Service Directory
- Service Usage
- Shielded VM
- Spanner
- Storage Transfer Service
- Terraform
- VPC
- VPC Service Controls
- Workforce Identity Federation
- Workload Identity Federation
<!-- AUTO-SYNC:AVAILABLE-API-SERVICES:END -->

---

## S3NS SecNumCloud 3.2 Qualification Status (PREMI3NS)

On **Cloud de Confiance by S3NS** (`u-france-east1`, PREMI3NS offering), services fall into three ANSSI **SecNumCloud 3.2** qualification categories (source: [s3ns.io/offres/premi3ns-cloud-de-confiance](https://www.s3ns.io/offres/premi3ns-cloud-de-confiance)):

- **Qualifié SecNumCloud 3.2:** Fully covered by the ANSSI SecNumCloud 3.2 qualification visa (and ISO 27001 / HDS certification).
- **Qualification en cours:** Available and documented on S3NS today, with ANSSI SecNumCloud 3.2 qualification currently in progress. Verify compliance requirements with the customer before using these services for workloads strictly mandated to run only on SecNumCloud-qualified services.
- **À venir:** Announced on the S3NS PREMI3NS roadmap; not yet generally available on S3NS.

<!-- AUTO-SYNC:SECNUMCLOUD-STATUS:START -->
**Summary (PREMI3NS catalog):** **29** `Qualifié SecNumCloud 3.2` | **13** `Qualification en cours` | **4** `À venir`

### Qualifié SecNumCloud 3.2 (29 services)

**Access Context Manager**, **Artifact Registry**, **BigQuery**, **BigQuery Reservation**, **Cloud Armor**, **Cloud DNS**, **Cloud Interconnect**, **Cloud Key Management Service**, **Cloud Load Balancing**, **Cloud Logging**, **Cloud Monitoring**, **Cloud NAT**, **Cloud Router**, **Cloud SQL**, **Cloud Storage**, **Cloud VPN**, **Compute Engine**, **Google Kubernetes Engine Autopilot**, **Identity and Access Management**, **Networking**, **Organization Policy**, **Pub/Sub**, **Resource Manager**, **Service Account Credentials**, **Service Directory**, **Service Usage**, **Virtual Private Cloud**, **Workforce identity federation**, **Workload identity federation using the Security Token Service API**.

### Qualification en cours (13 services — available on S3NS, ANSSI qualification in progress)

| Service (PREMI3NS) | Status | Documentation Hub |
|---|---|---|
| Access Transparency | `Qualification en cours` | Access Transparency |
| Bigtable | `Qualification en cours` | Bigtable |
| Cloud Quota | `Qualification en cours` | Cloud Quotas |
| Cloud Run | `Qualification en cours` | Cloud Run |
| Filestore | `Qualification en cours` | Filestore |
| Gemini platform | `Qualification en cours` | Agent Platform (Gemini Enterprise Agent Platform) |
| Managed Service for Apache Airflow | `Qualification en cours` | Managed Airflow (Cloud Composer 3) |
| Managed Service for Apache Spark | `Qualification en cours` | Managed Service for Apache Spark (Dataproc) |
| model garden | `Qualification en cours` | Agent Platform (Gemini Enterprise Agent Platform) |
| model registry | `Qualification en cours` | Agent Platform (Gemini Enterprise Agent Platform) |
| online inference | `Qualification en cours` | Agent Platform (Gemini Enterprise Agent Platform) |
| Secret Manager | `Qualification en cours` | Secret Manager |
| Storage Transfer Service | `Qualification en cours` | Storage Transfer Service |

### À venir (4 services — S3NS roadmap, not yet available)

**Cloud Asset Inventory**, **Cloud Build**, **Cloud Spanner**, **Network Connectivity Center**.
<!-- AUTO-SYNC:SECNUMCLOUD-STATUS:END -->

---

## Services by Category

### Compute & Containers

| Service | Status | S3NS SecNumCloud 3.2 | Description |
|---------|--------|----------------------|-------------|
| Compute Engine | Available | Qualifié SecNumCloud 3.2 | Scalable VMs (`C3`, `M3`, `A3 Edge`) and instance groups |
| Google Kubernetes Engine (GKE) | Available | Qualifié SecNumCloud 3.2 | Managed Kubernetes (Autopilot mode only) |
| Cloud Run | Available | Qualification en cours | Managed serverless container services and jobs (from Artifact Registry) |
| Cloud GPUs | Available | Qualifié SecNumCloud 3.2 | NVIDIA H100 GPU acceleration on `A3` machine series |
| Container-Optimized OS | Available | Qualifié SecNumCloud 3.2 | Optimized OS for running containers on Compute Engine and GKE |
| Shielded VM | Available | Qualifié SecNumCloud 3.2 | Hardened VMs with rootkit/bootkit protection |
| Hyperdisk | Available | Qualifié SecNumCloud 3.2 | High-performance block storage (`hyperdisk-balanced`) for VMs |

**Key limitations:** Machine types (`C3`, `M3`, `A3`), single-region zones, and disk types (`Hyperdisk`) are constrained to the sovereign cloud environment. See [product-differences.md](product-differences.md) for per-service constraints.

### AI & Machine Learning

| Service | Status | S3NS SecNumCloud 3.2 | Description |
|---------|--------|----------------------|-------------|
| Agent Platform (Gemini Enterprise Agent Platform) | Available | Qualification en cours | Model Garden, Model Registry, and synchronous online inference (`Predict`/`RawPredict`) for open-weight models (Gemma, Mistral) |
| BigQuery ML | Available | Qualifié SecNumCloud 3.2 | ML model training and inference via SQL (internal models only) |

**Key limitations:** Proprietary Gemini models, Model-as-a-Service, fine-tuning, batch inference, streaming/chat completion endpoints, and Vertex AI / Google Gen AI SDKs are unavailable.

### Networking

| Service | Status | S3NS SecNumCloud 3.2 | Description |
|---------|--------|----------------------|-------------|
| Virtual Private Cloud (VPC) | Available | Qualifié SecNumCloud 3.2 | Core network for workload connectivity (no default VPC auto-created) |
| Cloud DNS | Available | Qualifié SecNumCloud 3.2 | Managed private DNS zones and DNS server policies |
| Cloud Load Balancing | Available | Qualifié SecNumCloud 3.2 | Regional Application and Network Load Balancers (Premium Tier only) |
| Cloud VPN | Available | Qualifié SecNumCloud 3.2 | HA VPN IPsec tunnels to peer networks |
| Cloud Interconnect | Available | Qualifié SecNumCloud 3.2 | Dedicated Interconnect and Partner Interconnect (with MACsec) |
| Cloud Router | Available | Qualifié SecNumCloud 3.2 | Regional dynamic BGP route exchange |
| Cloud NAT | Available | Qualifié SecNumCloud 3.2 | Public NAT (IPv4-to-IPv4) outbound internet connectivity |
| Private Service Connect | Available | Qualifié SecNumCloud 3.2 | Private access to managed services and sovereign cloud APIs |
| Network Service Tiers | Available | Qualifié SecNumCloud 3.2 | Premium Network Service Tier |
| Cloud Next Generation Firewall (NGFW) | Available | Qualifié SecNumCloud 3.2 | Essentials and Standard tiers distributed firewall |
| VPC Service Controls | Available | Qualifié SecNumCloud 3.2 | Security perimeters for sovereign cloud services |
| Google Cloud Armor | Available | Qualifié SecNumCloud 3.2 | Standard tier DDoS and WAF protection for regional external ALB |
| Service Directory | Available | Qualifié SecNumCloud 3.2 | Service registry and private DNS discovery |

**Key limitations:** Global load balancers, Cloud CDN, Certificate Manager, Classic VPN, Cross-Cloud Interconnect, Private NAT, Standard Network Tier, and NGFW Enterprise (IPS/TLS inspection) are unavailable.

### Storage & Data Transfer

| Service | Status | S3NS SecNumCloud 3.2 | Description |
|---------|--------|----------------------|-------------|
| Cloud Storage | Available | Qualifié SecNumCloud 3.2 | Single-region object storage |
| Filestore | Available | Qualification en cours | Regional tier managed NFS file storage (1 TiB–9.75 TiB, Direct Peering) |
| Storage Transfer Service | Available | Qualification en cours | Bucket-to-bucket transfers and agent-based Amazon S3 transfers |
| Hyperdisk | Available | Qualifié SecNumCloud 3.2 | Scalable high-performance block storage |

**Key limitations:** Multi-region/dual-region buckets, Storage Insights, Basic/Zonal/Enterprise Filestore tiers, and agentless AWS / Azure Storage Transfer are unavailable.

### Databases

| Service | Status | S3NS SecNumCloud 3.2 | Description |
|---------|--------|----------------------|-------------|
| Cloud SQL | Available | Qualifié SecNumCloud 3.2 | Managed relational databases (MySQL and PostgreSQL, Enterprise Plus on C3) |
| Bigtable | Available | Qualification en cours | Managed NoSQL wide-column database (single-region, multi-zone replication, SSD/HDD) |

**Key limitations:** Cloud SQL Server engine, Spanner, Firestore, Memorystore, and AlloyDB are not available. Bigtable GoogleSQL, Data Boost, BigQuery federation, and cross-region replication are unavailable.

### Data Analytics & Orchestration

| Service | Status | S3NS SecNumCloud 3.2 | Description |
|---------|--------|----------------------|-------------|
| BigQuery | Available | Qualifié SecNumCloud 3.2 | Managed data warehouse with built-in ML |
| BigQuery Data Policy | Available | Qualifié SecNumCloud 3.2 | Data governance and access policies |
| BigQuery Reservation | Available | Qualifié SecNumCloud 3.2 | Capacity reservation management |
| BigQuery Storage | Available | Qualifié SecNumCloud 3.2 | High-throughput read/write API for analytics workloads |
| BigLake | Available | Qualifié SecNumCloud 3.2 | Query external data in Cloud Storage with access delegation |
| Managed Service for Apache Spark (Dataproc) | Available | Qualification en cours | Apache Spark clusters on Compute Engine (image 2.3+, `C3`/`M3`/`A3`) |
| Managed Airflow (Cloud Composer) | Available | Qualification en cours | Managed Apache Airflow Gen 3 (Composer 3, Highly Resilient Large/Custom) |
| Pub/Sub | Available | Qualifié SecNumCloud 3.2 | Regional event stream ingestion and messaging |

**Key limitations:** Serverless Spark, Spark on GKE, Composer 1/2, Dataflow, Dataform, Datastream, and Data Fusion are unavailable.

### Security and Identity

| Service | Status | S3NS SecNumCloud 3.2 | Description |
|---------|--------|----------------------|-------------|
| Identity and Access Management (IAM) | Available | Qualifié SecNumCloud 3.2 | Fine-grained access control for resources |
| Secret Manager | Available | Qualification en cours | Secret storage and versioning (automatic and regional replication, `v1` API) |
| Access Context Manager | Available | Qualifié SecNumCloud 3.2 | Basic attribute-based access levels (IP and geo conditions) |
| Access Transparency | Available | Qualification en cours | Near real-time logs of operator accesses during support cases |
| Cloud KMS | Available | Qualifié SecNumCloud 3.2 | Software key management and CMEK integration |
| Cloud External Key Manager (EKM) | Available | Qualifié SecNumCloud 3.2 | Externally managed encryption keys via VPC |
| API Keys | Available | — | API key creation and management |
| VPC Service Controls | Available | Qualifié SecNumCloud 3.2 | Security perimeters for data protection |
| Organization Policy Service | Available | Qualifié SecNumCloud 3.2 | Programmatic resource governance and constraints |
| Workforce Identity Federation | Available | Qualifié SecNumCloud 3.2 | External identity provider federation for human users |
| Workload Identity Federation | Available | Qualifié SecNumCloud 3.2 | External identity federation for workloads |
| Service Account Credentials | Available | Qualifié SecNumCloud 3.2 | Service account key and token management |
| Cloud Audit Logs | Available | Qualifié SecNumCloud 3.2 | Activity tracking and auditing |

**Key limitations:** Cloud HSM, KMS Autokey, Security Command Center, Binary Authorization, Certificate Authority Service, and Google Identity/Workspace accounts are not available.

### Observability

| Service | Status | S3NS SecNumCloud 3.2 | Description |
|---------|--------|----------------------|-------------|
| Cloud Logging | Available | Qualifié SecNumCloud 3.2 | Log storage, search, analysis, and sinks (Log buckets, Pub/Sub) |
| Cloud Monitoring | Available | Qualifié SecNumCloud 3.2 | Metric listing and PromQL / Prometheus API export |

**Key limitations:** Cloud Trace, Cloud Profiler, Error Reporting, Ops Agent, custom metrics, and native Monitoring dashboards/alerts are unavailable (use PromQL with Grafana).

### Application Development, Billing, and Resource Management

| Service | Status | S3NS SecNumCloud 3.2 | Description |
|---------|--------|----------------------|-------------|
| Artifact Registry | Available | Qualifié SecNumCloud 3.2 | Container (`Docker`), language (`NPM`), and OS package (`Apt`, `Yum`) repositories |
| Resource Manager | Available | Qualifié SecNumCloud 3.2 | Organization, folder, project, and tag management |
| Cloud Billing | Available | — | Operator-managed billing accounts and BigQuery billing export |
| Cloud Quotas | Available | Qualification en cours | Quota inspection and support-assisted quota adjustments |
| Service Usage | Available | Qualifié SecNumCloud 3.2 | API enablement and lifecycle management |
| API Discovery Service | Available | — | API metadata and discovery documents |
| Terraform | Available | — | Infrastructure provisioning via the Google Terraform provider |

<!-- AUTO-SYNC:ADDITIONAL-CATEGORY-SERVICES:START -->
### Newly Discovered Sovereign Cloud Services

| Service | Status | S3NS SecNumCloud 3.2 | Description |
|---------|--------|----------------------|-------------|
| Cloud Asset Inventory | Available | — | Landing, differences, guides, release notes |
| Cloud Build | Available | — | Landing, differences, guides, release notes |
| Gemini platform | Available | — | Landing, differences, guides, release notes |
| Spanner | Available | — | Landing, differences, guides, release notes |
<!-- AUTO-SYNC:ADDITIONAL-CATEGORY-SERVICES:END -->

---

## Discovered Documentation Inventory (Auto-Synced)

<!-- AUTO-SYNC:DISCOVERED-PRODUCTS-TABLE:START -->
Total scraped pages: **494** (Berlin GCD) / **493** (France S3NS).

| Service / Documentation Hub | Berlin Pages | S3NS Pages | S3NS SecNumCloud 3.2 | Differences Guide | Last Updated |
|---|---:|---:|---|---|---|
| Access Context Manager | 8 | 8 | Qualifié SecNumCloud 3.2 | `access-context-manager_tpc-differences.md` | 2026-12-17 |
| Access Transparency | 7 | 7 | Qualification en cours | — | 2026-12-17 |
| Agent Platform (Gemini Enterprise Agent Platform) | 6 | 6 | Qualification en cours | `gemini-enterprise-agent-platform_tpc-differences.md` | 2026-12-16 |
| API Keys | 4 | 4 | — | — | 2026-12-17 |
| Artifact Registry | 6 | 6 | Qualifié SecNumCloud 3.2 | `artifact-registry_tpc-differences.md` | 2026-12-17 |
| BigQuery | 16 | 16 | Qualifié SecNumCloud 3.2 | `bigquery_tpc-differences.md` | 2026-12-17 |
| Bigtable | 14 | 14 | Qualification en cours | `bigtable_tpc-differences.md` | 2026-12-17 |
| Cloud Armor | 3 | 3 | Qualifié SecNumCloud 3.2 | `armor_tpc-differences.md` | 2026-12-17 |
| Cloud Asset Inventory | 17 | 17 | — | `asset-inventory_tpc-differences.md` | 2026-12-17 |
| Cloud Billing | 7 | 7 | — | `billing_tpc-differences.md` | 2026-12-17 |
| Cloud Build | 14 | 14 | — | `build_tpc-differences.md` | 2026-12-17 |
| Cloud DNS | 8 | 8 | Qualifié SecNumCloud 3.2 | `dns_tpc-differences.md` | 2026-12-17 |
| Cloud Interconnect | 2 | 2 | Qualifié SecNumCloud 3.2 | `network-connectivity_interconnect_tpc-differences.md` | 2026-12-17 |
| Cloud KMS | 8 | 8 | Qualifié SecNumCloud 3.2 | `kms_tpc-differences.md` | 2026-12-17 |
| Cloud Load Balancing | 3 | 3 | Qualifié SecNumCloud 3.2 | `load-balancing_tpc-differences.md` | 2026-12-17 |
| Cloud Logging | 10 | 10 | Qualifié SecNumCloud 3.2 | `logging_tpc-differences.md` | 2026-12-17 |
| Cloud Monitoring | 4 | 4 | Qualifié SecNumCloud 3.2 | `monitoring_tpc-differences.md` | 2026-12-17 |
| Cloud NAT | 3 | 3 | Qualifié SecNumCloud 3.2 | `nat_tpc-differences.md` | 2026-12-17 |
| Cloud NGFW | 3 | 3 | Qualifié SecNumCloud 3.2 | `firewall_tpc-differences.md` | 2026-12-17 |
| Cloud Quotas | 29 | 29 | Qualification en cours | `quotas_tpc-differences.md` | 2026-12-17 |
| Cloud Router | 2 | 2 | Qualifié SecNumCloud 3.2 | `network-connectivity_router_tpc-differences.md` | 2026-12-17 |
| Cloud Run | 15 | 15 | Qualification en cours | `run_tpc-differences.md` | 2026-12-17 |
| Cloud SQL | 3 | 3 | Qualifié SecNumCloud 3.2 | `sql_tpc-differences.md` | 2026-12-17 |
| Cloud Storage | 10 | 10 | Qualifié SecNumCloud 3.2 | `storage_tpc-differences.md` | 2026-12-17 |
| Cloud VPN | 2 | 2 | Qualifié SecNumCloud 3.2 | `network-connectivity_vpn_concepts_tpc-differences.md` | 2026-12-17 |
| Compute Engine | 12 | 12 | Qualifié SecNumCloud 3.2 | `compute_tpc-differences.md` | 2026-12-17 |
| Container-Optimized OS | 3 | 3 | Qualifié SecNumCloud 3.2 | `container-optimized-os_tpc-differences.md` | 2026-12-17 |
| Filestore | 16 | 16 | Qualification en cours | `filestore_tpc-differences.md` | 2026-12-17 |
| Gemini platform | 1 | 1 | — | `gemini_platform_tpc-differences.md` | 2026-12-11 |
| Google Cloud CLI (gcloud SDK) | 2 | 2 | — | — | 2026-12-17 |
| Google Kubernetes Engine (GKE) | 9 | 9 | Qualifié SecNumCloud 3.2 | `kubernetes-engine_tpc-differences.md` | 2026-12-17 |
| IAM | 18 | 18 | Qualifié SecNumCloud 3.2 | `iam_tpc-differences.md` | 2026-12-17 |
| Managed Airflow (Cloud Composer 3) | 18 | 18 | Qualification en cours | `composer_tpc-differences.md` | 2026-12-17 |
| Managed Service for Apache Spark (Dataproc) | 10 | 10 | Qualification en cours | `managed-spark_tpc-differences.md` | 2026-12-17 |
| Network Service Tiers | 3 | 3 | Qualifié SecNumCloud 3.2 | `network-tiers_tpc-differences.md` | 2026-12-17 |
| Organization Policy | 3 | 3 | Qualifié SecNumCloud 3.2 | `organization-policy_tpc-differences.md` | 2026-12-17 |
| Pub/Sub | 11 | 11 | Qualifié SecNumCloud 3.2 | `pubsub_tpc-differences.md` | 2026-12-17 |
| Resource Manager | 11 | 11 | Qualifié SecNumCloud 3.2 | `resource-manager_tpc-differences.md` | 2026-12-17 |
| Secret Manager | 10 | 10 | Qualification en cours | `secret-manager_tpc-differences.md` | 2026-12-17 |
| Service Directory | 2 | 2 | Qualifié SecNumCloud 3.2 | — | 2026-12-17 |
| Service Usage | 9 | 9 | Qualifié SecNumCloud 3.2 | `service-usage_tpc-differences.md` | 2026-12-17 |
| Spanner | 25 | 25 | — | `spanner_tpc-differences.md` | 2026-12-17 |
| Storage Transfer Service | 8 | 8 | Qualification en cours | `storage-transfer_tpc-differences.md` | 2026-12-10 |
| Terraform | 32 | 32 | — | `terraform_tpc-differences.md` | 2026-12-17 |
| VPC | 7 | 7 | Qualifié SecNumCloud 3.2 | `vpc_tpc-differences.md` | 2026-12-17 |
| VPC Service Controls | 3 | 3 | Qualifié SecNumCloud 3.2 | `vpc-service-controls_tpc-differences.md` | 2026-12-17 |
<!-- AUTO-SYNC:DISCOVERED-PRODUCTS-TABLE:END -->

---

## Recent Sovereign Cloud Release Notes (Auto-Synced)

The following table summarizes the most recent sovereign cloud release notes extracted automatically from `docs-raw-s3ns/release-notes.md` and `docs-raw/release-notes.md`:

<!-- AUTO-SYNC:RECENT-RELEASE-NOTES:START -->
| Date | Product | Type | Summary |
|---|---|---|---|
| December 16, 2026 | **Google Kubernetes Engine** | `Change` | This is an update to the release note about GKE 1.36 availability in the Stable channel published on November 30, 2026. |
| December 14, 2026 | **Google Kubernetes Engine** | `Feature` | The `reconcileConnections` field on the ServiceAttachment custom resource is generally available in Standard and Autopilot clusters that run GKE version 1.36.0-gke.2459000 or later. Use this field to control whether updates to the Private Service Connect consumer allow and reject lists apply to existing connections as well as new ones. For more information, see [ServiceAttachment fields](https://documentation.s3ns.fr/kubernetes-engine/docs/how-to/internal-load-balancing-across-vpc-net#fields). |
| December 14, 2026 | **Virtual Private Cloud** | `Feature` | **General Availability**: VPC Flow Logs adds the `encryption_details` field to report the encryption state of traffic flows. For more information, see EncryptionDetails field format (`/vpc/docs/about-flow-logs-records#encryption-details`). |
| December 11, 2026 | **Google Kubernetes Engine** | `Security` | A privilege escalation vulnerability in Google Kubernetes Engine (GKE) allows a principal with limited permissions to obtain the permissions of a more privileged IAM service account in the same Google Cloud project. |
| December 11, 2026 | **Google Kubernetes Engine** | `Security` | A vulnerability (CVE-2026-126533) was discovered in Kubernetes `kube-controller-manager` and `client-go`'s metadata client. This vulnerability could enable cluster-wide privilege escalation on GKE Standard and root privilege escalation on GKE Autopilot nodes. |
| December 11, 2026 | **Virtual Private Cloud** | `Feature` | **General Availability**: You can use Private Service Connect propagated connections (`/vpc/docs/about-propagated-connections`) with endpoints that access published services (`/vpc/docs/about-accessing-vpc-hosted-services-endpoints`). With propagated connections, consumer VPC spokes connected to the same Network Connectivity Center hub can privately access published services through endpoints in another consumer VPC spoke. |
| December 10, 2026 | **Google Kubernetes Engine** | `Change` | **(2026-R53) Version updates:** GKE cluster versions have been updated. |
| December 10, 2026 | **Google Kubernetes Engine** | `Feature` | In GKE version 1.37.3-gke.1094000 or later (which includes Cloud Storage FUSE version 4.0 or later), the Cloud Storage FUSE CSI driver enables the gRPC protocol by default to increase data throughput and reduce network overhead when you create a cluster or newly enable the driver for all machine types. On existing clusters that already have the driver enabled and upgrade to version 1.37.3-gke.1094000 or later, the driver enables the gRPC protocol by default on supported [high-performance machine types](https://documentation.s3ns.fr/storage/docs/cloud-storage-fuse/automated-configurations), while standard machine types continue to use the HTTP/1.1 protocol. |
| December 10, 2026 | **Virtual Private Cloud** | `Feature` | **General Availability**: Service producers can enable VPC-scoped DNS resolution (`/vpc/docs/about-private-service-connect-interfaces#dns`) for Private Service Connect interfaces. Producer workloads can resolve records in Cloud DNS private zones that are visible to the consumer's VPC network and reach internal resources by using their domain names. |
| December 09, 2026 | **Google Kubernetes Engine** | `Feature` | Network endpoint group (NEG) pre-provisioning is generally available in GKE version 1.36.2-gke.3104000 or later. You can create empty zonal `GCE_VM_IP_PORT` NEGs in specific zones, or in all zones in a region, when you create a Service, regardless of whether the cluster has nodes in those zones. To pre-provision NEGs, add the `zones` parameter to the `cloud.google.com/neg` Service annotation. Pre-provisioning lets you automate infrastructure deployments, such as attaching NEGs to backend services, without waiting for workloads to deploy. For more information, see Pre-provisioning empty NEGs (`/kubernetes-engine/docs/how-to/standalone-neg#pre-provisioning`). |
| December 08, 2026 | **Cloud Load Balancing** | `Breaking` | Cloud Load Balancing is enforcing a 180 KiB maximum combined size for client request `Cookie` headers in HTTP/2 requests to the following services: |
| December 08, 2026 | **Google Kubernetes Engine** | `Change` | **(2026-R52) Version updates:** GKE cluster versions have been updated. |
<!-- AUTO-SYNC:RECENT-RELEASE-NOTES:END -->

---

## Notable Unavailable Services

The following commonly used Google Cloud services are **NOT** available in GCD or S3NS:

<!-- AUTO-SYNC:NOTABLE-UNAVAILABLE-SERVICES:START -->
- **AI/ML:** Proprietary Gemini APIs, Vertex AI Training/Pipelines/AutoML, Vision AI, Natural Language AI, Translation AI
- **Databases:** Firestore, Memorystore (Redis/Memcached), AlloyDB, Database Migration Service
- **Data:** Dataflow, Dataform, Data Fusion, Datastream, Analytics Hub, Serverless Spark
- **Serverless:** App Engine, Cloud Run functions / Cloud Functions, Cloud Scheduler, Cloud Tasks, Eventarc
- **CI/CD:** Cloud Deploy, Cloud Source Repositories
- **Observability:** Cloud Trace, Cloud Profiler, Error Reporting, Ops Agent
- **Security:** Cloud HSM, Security Command Center, Binary Authorization, Certificate Authority Service, Identity-Aware Proxy (IAP), Managed Microsoft AD
- **Networking:** Cloud CDN, Certificate Manager, Classic VPN, Cross-Cloud Interconnect, Network Connectivity Center (`À venir` on S3NS roadmap)
- **Other:** Cloud Shell, Apigee, API Gateway, Firebase
<!-- AUTO-SYNC:NOTABLE-UNAVAILABLE-SERVICES:END -->

---

## Developer Tools and SDK Support

Client libraries are supported for: C#/.NET, C++, Go, Java, JavaScript/Node.js, PHP, Python, Ruby, Rust (always configure `GOOGLE_CLOUD_UNIVERSE_DOMAIN`).

The Google Cloud CLI (`gcloud`) is the primary command-line interface for managing resources when configured with the sovereign cloud universe domain.
