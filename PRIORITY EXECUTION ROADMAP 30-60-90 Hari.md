# PRIORITY EXECUTION ROADMAP 30-60-90 Hari (v2.2)
> **Project:** SBA-Agentic (Smart Business Assistant)  
> **Classification:** Internal / Production Readiness  
> **Last Updated:** 2025-12-28  

Dokumen ini mendefinisikan rencana eksekusi taktis untuk mentransformasi **SBA-Agentic** dari fase fondasi menuju sistem **enterprise-grade** yang siap produksi, scalable, dan observability-driven dalam waktu 90 hari.

---

## 1. Executive Summary
Roadmap ini berfokus pada empat pilar utama:
1.  **Production Readiness**: Memastikan infrastruktur stabil, aman, dan terotomatisasi.
2.  **Scalability**: Desain arsitektur yang mampu menangani lonjakan beban kerja agentic secara dinamis.
3.  **Observability**: Visibilitas end-to-end terhadap penalaran (*reasoning*) dan eksekusi agent.
4.  **Enterprise Compliance**: Memenuhi standar keamanan dan regulasi industri.

---

## 2. Current State & Gap Analysis

### 2.1 Current State Analysis
*   **Arsitektur**: Micro-orchestration dengan Reasoning Chain (Analysis -> Planning -> Execution -> Review) sudah terdefinisi.
*   **Rule System**: Struktur `.trae/rules/` sudah ada namun enforcement otomatis masih dalam tahap awal.
*   **Data Layer**: Menggunakan Supabase (Postgres + Vector) dan Prisma.
*   **Auth**: Clerk sudah terintegrasi untuk multi-tenancy.
*   **Documentation**: Struktur Docusaurus sudah siap tetapi konten teknis masih tersebar.
*   **Testing**: Unit testing dasar sudah ada (Vitest), namun integration dan E2E testing belum mencakup 100% alur kritis.

### 2.2 Identifikasi Bottleneck & Limitation
*   **Manual Deployment**: Proses deployment ke staging masih memerlukan intervensi manual yang signifikan.
*   **Observability Gap**: Belum ada dashboard terpusat untuk memantau "Agent Health" (latency reasoning vs execution).
*   **Scaling Limitation**: Saat ini masih berbasis single-instance orkestrator; belum mendukung horizontal scaling otomatis.
*   **Compliance**: Belum ada audit trail yang memenuhi standar SOC2/GDPR untuk interaksi AI.

### 2.3 Gap Analysis & Effort Estimation (Technical & Functional)

| Gap Area | Deskripsi Gap | Target State | Effort (Person-Days) | Prioritas |
| :--- | :--- | :--- | :--- | :--- |
| **Multi-tenancy** | Isolasi data antar tenant belum diverifikasi secara ketat di level RLS Supabase. | Zero cross-tenant data leakage dengan audit trail. | 12 | High |
| **CI/CD Pipeline** | Belum ada automated rollback & canary release. | Fully automated zero-downtime deployment. | 10 | High |
| **AgentOps Dashboard** | Visibilitas token cost & latency per agent run masih manual. | Real-time monitoring of reasoning & tool usage. | 15 | High |
| **Horizontal Scaling** | Orkestrator masih bersifat stateful di memori lokal. | Stateless orchestrator pods with Redis session management. | 20 | Medium |
| **Disaster Recovery** | Belum ada prosedur failover otomatis antar region. | RTO < 4 jam, RPO < 15 menit. | 12 | Medium |
| **Audit Logging** | Input/Output LLM belum disimpan secara permanen & immutable. | SOC2 compliant immutable audit trail. | 8 | High |
| **Vector Indexing** | Performa RAG menurun seiring bertambahnya dokumen. | Optimized HNSW indexing & semantic cache. | 10 | Medium |

---

## 3. Matriks Prioritas Tugas

| Tugas | Dampak Bisnis | Kompleksitas Teknis | Urgensi |
| :--- | :--- | :--- | :--- |
| **CI/CD Staging/Prod** | High | Medium | High |
| **AgentOps Monitoring** | High | High | High |
| **Auto-scaling Logic** | Medium | High | Medium |
| **Backup & Recovery Plan** | High | Medium | Medium |
| **Security Compliance Audit** | Medium | Medium | Low |
| **Multi-tenant RLS Review** | High | High | High |

---

## 4. Timeline Eksekusi & RACI Matrix

**Rencana RACI Matrix:**
- **R**: Responsible (Pelaksana)
- **A**: Accountable (Penanggung Jawab/Pemberi Keputusan)
- **C**: Consulted (Konsultan/Expert)
- **I**: Informed (Diberi Informasi)

### 🚀 PHASE 1: 0-30 Hari — Solid Foundation & Observability
**Goal:** Menyiapkan lingkungan produksi yang stabil dan visibilitas penuh.

| ID | Tugas | Detail Deskripsi | Durasi (Minggu) | Effort (Days) | R | A | C | I | Dependensi |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1.1 | Setup Staging & Prod | Provisioning VPC, IAM, RDS, & Cluster via Terraform. | W1-W2 | 7 | DE | TL | BE | - | None |
| 1.2 | CI/CD Pipeline | Github Actions untuk lint, build, test, & deploy canary. | W2-W3 | 5 | DE | TL | BE | QA | 1.1 |
| 1.3 | Centralized Logging | Integrasi Winston/Pino ke ELK/Loki. | W2-W3 | 5 | BE | TL | DE | - | 1.2 |
| 1.4 | AgentOps Dashboard | Dashboard Grafana untuk reasoning latency & tool error. | W3-W4 | 8 | BE | TL | DE | PO | 1.3 |
| 1.5 | Alerting System | Setup alert threshold di Prometheus/PagerDuty. | W4 | 5 | DE | TL | QA | - | 1.4 |

**Deliverables Fase 1:**
- [ ] Infrastruktur Staging/Production Aktif (Terraform State).
- [ ] Pipeline CI/CD (Github Actions Workflow).
- [ ] Dashboard Monitoring & Alerting (Grafana JSON).
- [ ] Runbook Operasional v1.0.

---

### 📈 PHASE 2: 31-60 Hari — Scalability & Performance
**Goal:** Memastikan sistem dapat tumbuh seiring dengan bertambahnya tenant dan beban kerja.

| ID | Tugas | Detail Deskripsi | Durasi (Minggu) | Effort (Days) | R | A | C | I | Dependensi |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 2.1 | K8s Containerization | Dockerizing all services & Helm chart creation. | W5-W6 | 6 | DE | TL | BE | - | Phase 1 |
| 2.2 | Horizontal Scaling | HPA setup berdasarkan custom metrics (queue depth). | W6-W7 | 7 | DE | TL | BE | - | 2.1 |
| 2.3 | Intelligent Caching | Redis caching untuk tool results & reasoning steps. | W7-W8 | 5 | BE | TL | - | - | 2.1 |
| 2.4 | Database Tuning | Indexing pgvector & optimization query Prisma. | W7-W8 | 7 | BE | TL | - | - | 2.1 |
| 2.5 | Capacity Planning | Load testing via K6 untuk benchmark sistem. | W8 | 5 | QA | TL | DE | PO | 2.2 |

**Deliverables Fase 2:**
- [ ] Helm Charts untuk Deployment.
- [ ] Cluster K8s dengan HPA Aktif.
- [ ] Laporan Benchmarking & Capacity Planning.

---

### 🛡️ PHASE 3: 61-90 Hari — Enterprise-Grade & Compliance
**Goal:** Memenuhi standar keamanan tertinggi dan keandalan sistem.

| ID | Tugas | Detail Deskripsi | Durasi (Minggu) | Effort (Days) | R | A | C | I | Dependensi |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 3.1 | Audit Trail | Immutable logging untuk semua I/O LLM (SOC2 ready). | W9-W10 | 8 | BE | TL | QA | PO | Phase 2 |
| 3.2 | Data Compliance | PII masking & automated data deletion policy. | W10-W11 | 7 | BE | TL | QA | - | 3.1 |
| 3.3 | Backup & Recovery | Point-in-time recovery setup untuk Supabase. | W11 | 5 | DE | TL | - | - | 1.1 |
| 3.4 | Disaster Recovery | Multi-region replication design & DR Drill. | W11-W12 | 10 | DE | TL | BE | - | 3.3 |

**Deliverables Fase 3:**
- [ ] Audit Log Store (S3/CloudWatch).
- [ ] Laporan Kepatuhan Keamanan.
- [ ] Disaster Recovery Plan (DRP) Document.

---

## 5. Arsitektur Sistem Detail

### 5.1 Detailed Component Interaction (Sequence Diagram)
Diagram ini menunjukkan alur eksekusi task produksi dengan validasi rule dan monitoring.

```mermaid
sequenceDiagram
    participant U as User (Client)
    participant G as API Gateway (Auth/Rate Limit)
    participant O as Orchestrator (K8s Pod)
    participant R as Rule Engine (.trae/rules)
    participant D as Data Store (Supabase/Redis)
    participant L as LLM Service (OpenAI/Anthropic)
    participant M as Monitoring (Prometheus/Loki)

    U->>G: Kirim Task Request
    G->>G: Verifikasi JWT (Clerk)
    G->>O: Forward Task
    O->>D: Ambil Context & History
    O->>R: Validasi Request terhadap Business Rules
    R-->>O: Validated / Rejected
    
    loop Reasoning Cycle
        O->>L: Generate Plan (Reasoning)
        L-->>O: Plan (JSON)
        O->>M: Log Token Usage & Latency
        O->>R: Review Plan vs Safety Guardrails
        O->>D: Simpan State
    end
    
    O-->>U: Final Response (Streaming)
    O->>M: Update KPI (Success/Fail)
```

---

## 6. Contoh Konfigurasi Teknis (Tactical)

### 6.1 CI/CD: Github Actions Snippet (Production Deploy)
```yaml
name: Production Deployment
on:
  push:
    tags: ['v*']

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build & Push Docker
        run: |
          docker build -t sba-agentic/orchestrator:${{ github.ref_name }} .
          docker push sba-agentic/orchestrator:${{ github.ref_name }}
      - name: Deploy to K8s (Canary)
        run: |
          helm upgrade --install sba-prod ./charts/sba-agentic \
            --set image.tag=${{ github.ref_name }} \
            --set strategy.canary.enabled=true
```

### 6.2 Monitoring: Prometheus Alert Rule
```yaml
groups:
- name: SBA-Agentic-Alerts
  rules:
  - alert: HighReasoningLatency
    expr: agent_reasoning_duration_seconds_p95 > 10
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "Reasoning latency is too high on {{ $labels.instance }}"
```

---

## 7. Checklist Implementasi

### 7.1 Pra-Deployment Checklist (Staging/Production)
- [ ] **Infrastructure**: Terraform plan telah di-review & apply sukses.
- [ ] **Secrets**: Semua API keys (OpenAI, Clerk, Supabase) sudah di Vault.
- [ ] **Database**: Migration script telah dijalankan & divalidasi.
- [ ] **SSL/TLS**: Sertifikat aktif & DNS sudah pointing ke Load Balancer.
- [ ] **Multi-tenancy**: RLS policies di Supabase telah di-audit untuk isolasi data.
- [ ] **Observability**: Prometheus exporter & Loki sidecar sudah aktif.

### 7.2 Post-Deployment Validation
- [ ] **Health Check**: Semua pods berstatus `Running`.
- [ ] **Smoke Test**: Login via Clerk & 1 Agent Run (Reasoning -> Execution).
- [ ] **Logging**: Log muncul di Grafana Explore (Loki).
- [ ] **Metrics**: Dashboard Grafana menampilkan trafik masuk.
- [ ] **Alerting**: Uji coba firing manual untuk alert kritis.

---

## 8. Alokasi Sumber Daya & Anggaran

### 8.1 Tim (Roles & Headcount)
- **1x Tech Lead**: Arsitektur, Code Review, & Governance.
- **2x Backend Engineers**: Core logic, tool integration, & data layer.
- **1x DevOps Engineer**: Infra, CI/CD, K8s, & Observability.
- **1x QA/Security**: Automated testing, compliance audit, & security scanning.

### 8.2 Estimasi Anggaran (Monthly)
| Item | Deskripsi | Est. Cost (USD) |
| :--- | :--- | :--- |
| **Cloud Infra** | AWS/GCP (K8s, DB, Redis, Bandwidth) | $1,500 - $2,500 |
| **LLM APIs** | OpenAI / Anthropic (Production Load) | $2,000 - $5,000 |
| **SaaS Tools** | Clerk, Sentry, PagerDuty, Github | $500 - $1,000 |
| **Total Est.** | | **$4,000 - $8,500** |

---

## 9. Key Performance Indicators (KPIs)

### 9.1 Metrik Teknis
| Metrik | Target | Deskripsi |
| :--- | :--- | :--- |
| **System Uptime** | 99.9% | Availability layanan di Production. |
| **Reasoning Latency (p95)** | < 5 detik | Waktu rata-rata agent untuk membuat rencana. |
| **Throughput** | > 100 Req/sec | Kapasitas sistem menangani request konkuren. |
| **Error Rate** | < 0.5% | Persentase kegagalan eksekusi teknis. |

### 9.2 Metrik Bisnis
| Metrik | Target | Deskripsi |
| :--- | :--- | :--- |
| **Conversion Rate** | +15% | Peningkatan efisiensi user setelah menggunakan agent. |
| **ROI (Return on Investment)** | > 3x | Penghematan biaya operasional dibanding biaya sistem. |
| **User Retention** | > 80% | Persentase user aktif yang kembali menggunakan agent. |

---

## 10. Rencana Pengujian (Testing Plan)

### 10.1 Skenario Utama & Kriteria Akseptasi
| ID | Skenario | Deskripsi | Kriteria Akseptasi |
| :--- | :--- | :--- | :--- |
| **TS-01** | Multi-tenant Isolation | Akses data antar tenant berbeda. | 403 Forbidden / Data tidak ditemukan. |
| **TS-02** | Auto-scaling Load | Lonjakan request dari 10 ke 100 req/sec. | Pod bertambah otomatis & latency stabil < 10s. |
| **TS-03** | Region Failover | Region utama down (simulasi). | Sistem beralih ke region backup dalam < 30 menit. |
| **TS-04** | Tool Failure | API pihak ketiga (mis: ERP) timeout. | Agent melakukan retry 3x & memberikan fallback log. |

### 10.2 Jadwal Testing
| Minggu | Fokus Pengujian | Tipe Tes |
| :--- | :--- | :--- |
| W1-W2 | Core Logic | Unit & Integration |
| W3-W4 | Infrastructure | Load & Stress Testing |
| W5-W6 | Security | Penetration Testing & Auth Audit |
| W7-W8 | End-to-End | User Acceptance Testing (UAT) |
| W9-W12 | DR & Compliance | Disaster Recovery Drill & SOC2 Mock Audit |

---

## 11. Glosarium & Change Log

### 11.1 Glosarium (Technical Terms)
*   **Reasoning Chain**: Urutan langkah logis yang diambil agent untuk menyelesaikan tugas.
*   **AgentOps**: Metodologi operasional untuk mengelola lifecycle dan performa agen AI.
*   **RAG (Retrieval-Augmented Generation)**: Teknik memberikan konteks tambahan ke LLM dari database vector.
*   **Canary Deployment**: Strategi rilis bertahap ke sebagian kecil trafik untuk meminimalkan risiko.
*   **HPA (Horizontal Pod Autoscaler)**: Fitur K8s untuk menambah/mengurangi jumlah pod secara otomatis.
*   **RTO/RPO**: Recovery Time Objective / Recovery Point Objective (target pemulihan bencana).
*   **Immutable Audit Trail**: Log yang tidak dapat diubah setelah ditulis untuk kepentingan audit.

### 11.2 Change Log
| Versi | Tanggal | Penulis | Deskripsi |
| :--- | :--- | :--- | :--- |
| v1.0 | 2025-12-28 | SBA-Agent | Draft awal roadmap. |
| v2.0 | 2025-12-28 | Super Agent | Ekspansi detail teknis, arsitektur, dan compliance. |
| v2.1 | 2025-12-28 | Super Agent | Penambahan RACI Matrix, Detail Effort, Config Snippets, & Budget. |
| v2.2 | 2025-12-28 | Super Agent | Penambahan Business KPIs, Detailed Sequence Diagram, Comprehensive Checklists, & Akseptasi Testing. |
