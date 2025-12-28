# 🏗️ Agent Control Plane (ACP) Production Schema Design
**Version:** 2.0.0 | **Status:** Production-Ready | **Classification:** Internal | **Author:** Super Agent

Dokumen ini mendefinisikan skema modular dan komprehensif untuk **Agent Control Plane (ACP)**, yang berfungsi sebagai pusat tata kelola, orkestrasi, dan keamanan untuk seluruh ekosistem agent di SBA-Agentic.

---

## 📂 1. Struktur Utama & Namespace Modular

Skema ACP dipecah menjadi beberapa namespace untuk memastikan skalabilitas dan pemisahan kekhawatiran (*Separation of Concerns*).

### 1.1 Namespace Overview
- `ACP.Core`: Kontrak dasar, request/response, dan versioning.
- `ACP.Identity`: Identitas agent, tenant, dan user context.
- `ACP.Lifecycle`: State machine, transisi, dan hooks.
- `ACP.Security`: RBAC, Policy Enforcement (DSL), dan Data Masking.
- `ACP.Operations`: Observability, Tracing, Retry, dan Escalation.
- `ACP.Governance`: Audit trail, Metadata imutabel, dan Error semantics.

### 1.2 TypeScript Interfaces (Base Contracts)

```typescript
/**
 * @namespace ACP.Core
 * @description Kontrak inti untuk komunikasi Agent Control Plane.
 * Mengatur standarisasi request/response lintas modul.
 */
export namespace ACPCore {
  /** Versi skema untuk menjamin backward compatibility */
  export type SchemaVersion = "1.0.0" | "2.0.0";
  
  /** Lingkungan eksekusi yang valid */
  export type Environment = "dev" | "staging" | "prod";

  /**
   * @interface Request
   * @description Struktur pembungkus untuk setiap instruksi yang dikirim ke ACP.
   */
  export interface Request<T = any> {
    /** Unique ID untuk pelacakan request (UUID v4) */
    readonly requestId: string;
    /** Versi skema yang digunakan */
    readonly version: SchemaVersion;
    /** Timestamp saat request dibuat (ISO-8601) */
    readonly timestamp: string;
    /** Konteks identitas pengirim (Tenant & Agent) */
    readonly identity: ACPIdentity.IdentityContext;
    /** Status lifecycle saat ini dari request */
    readonly lifecycle: ACPLifecycle.StateContext;
    /** Aturan keamanan dan kebijakan akses */
    readonly security: ACPSecurity.SecurityContext;
    /** Opsi operasional (Tracing, Retry) */
    readonly operations: ACPOperations.OpsContext;
    /** Payload data spesifik untuk tugas agent */
    readonly payload: T;
    /** Metadata tambahan untuk audit dan governance */
    readonly metadata: ACPGovernance.ExecutionMetadata;
  }

  /**
   * @interface Response
   * @description Hasil eksekusi dari instruksi agent.
   */
  export interface Response<R = any> {
    /** ID unik untuk response ini */
    readonly responseId: string;
    /** Referensi ke ID request asal */
    readonly requestId: string;
    /** Status akhir eksekusi */
    readonly status: ACPGovernance.ExecutionStatus;
    /** Hasil data jika eksekusi berhasil */
    readonly data?: R;
    /** Daftar error jika terjadi kegagalan */
    readonly errors?: ACPGovernance.ErrorDetail[];
    /** Jejak eksekusi (Audit/Trace) */
    readonly trace: ACPOperations.TraceEntry[];
    /** Metrik performa eksekusi */
    readonly metrics: ACPOperations.ExecutionMetrics;
    /** Tanda tangan digital untuk verifikasi integritas data */
    readonly signature?: string;
  }
}
```

### 1.3 Runtime Validation (Zod Schemas)
Untuk memastikan validitas data di runtime, setiap interface didukung oleh skema `zod`. Skema ini menjamin bahwa setiap request yang masuk ke Control Plane mematuhi kontrak sebelum diproses lebih lanjut.

```typescript
import { z } from 'zod';

/** Skema Validasi Identitas */
const IdentitySchema = z.object({
  tenant: z.object({
    id: z.string(),
    name: z.string(),
    tier: z.enum(["free", "pro", "enterprise"]),
    featureFlags: z.record(z.union([z.boolean(), z.string(), z.number()]))
  }),
  agent: z.object({
    id: z.string(),
    type: z.string(),
    version: z.string(),
    capabilities: z.array(z.string())
  }),
  actor: z.object({
    id: z.string(),
    role: z.string(),
    metadata: z.record(z.any()).optional()
  }).optional()
});

/** Skema Validasi Utama untuk Request ACP */
export const RequestSchema = z.object({
  requestId: z.string().uuid(),
  version: z.enum(["1.0.0", "2.0.0"]),
  timestamp: z.string().datetime(),
  identity: IdentitySchema,
  lifecycle: z.object({
    current: z.string(),
    history: z.array(z.any())
  }),
  security: z.object({
    rbac: z.object({
      role: z.string(),
      permissions: z.array(z.string())
    }),
    signature: z.string().optional()
  }),
  payload: z.any(),
  metadata: z.object({
    checksum: z.string(),
    isImmutable: z.boolean()
  })
});
```

---

## 📜 2. Komponen Wajib (Mandatory Components)

### 2.1 Data Contracts & Versioning
Setiap payload harus divalidasi terhadap JSON Schema yang sesuai dengan versinya. Strategi **Backward Compatibility** menggunakan *adapter pattern* untuk mentransformasi request versi lama ke versi terbaru sebelum diproses oleh Orchestrator.

```typescript
/**
 * @namespace ACP.Identity
 * @description Mengelola identitas dan konteks tenant untuk setiap request.
 */
export namespace ACPIdentity {
  /**
   * @interface IdentityContext
   * @description Gabungan konteks identitas untuk validasi akses.
   */
  export interface IdentityContext {
    /** Informasi penyewa (Tenant) */
    readonly tenant: TenantInfo;
    /** Informasi agent yang melakukan request */
    readonly agent: AgentInfo;
    /** Informasi aktor (User/System) yang memicu aksi */
    readonly actor?: ActorInfo;
  }

  /**
   * @interface TenantInfo
   * @description Data spesifik penyewa untuk isolasi data dan fitur.
   */
  export interface TenantInfo {
    /** ID Unik Tenant */
    readonly id: string;
    /** Nama tampilan Tenant */
    readonly name: string;
    /** Tingkatan layanan (untuk kuota dan limit) */
    readonly tier: "free" | "pro" | "enterprise";
    /** Flag fitur aktif untuk tenant ini */
    readonly featureFlags: Record<string, boolean | string | number>;
  }

  /**
   * @interface AgentInfo
   * @description Metadata agent untuk orkestrasi.
   */
  export interface AgentInfo {
    /** ID Unik Agent */
    readonly id: string;
    /** Tipe agent (misal: 'researcher', 'coder') */
    readonly type: string;
    /** Versi agent */
    readonly version: string;
    /** Daftar kemampuan (capabilities) yang dimiliki agent */
    readonly capabilities: string[];
  }

  /**
   * @interface ActorInfo
   * @description Identitas subjek yang memicu eksekusi.
   */
  export interface ActorInfo {
    /** ID User atau ID Sistem */
    readonly id: string;
    /** Peran aktor dalam sistem */
    readonly role: string;
    /** Metadata tambahan aktor */
    readonly metadata?: Record<string, any>;
  }
}
```

### 2.2 Data Contracts for Common Scenarios
Definisi payload standar untuk skenario interaksi agent yang paling umum.

```typescript
/**
 * @namespace ACP.Payloads
 * @description Kontrak data spesifik untuk berbagai tipe tugas agent.
 */
export namespace ACPPayloads {
  /**
   * @interface ToolCall
   * @description Payload untuk instruksi pemanggilan tool eksternal.
   */
  export interface ToolCall {
    /** Nama tool yang akan dipanggil */
    toolName: string;
    /** Argumen untuk tool tersebut */
    arguments: Record<string, any>;
    /** Timeout khusus untuk pemanggilan tool ini (ms) */
    timeoutMs?: number;
  }

  /**
   * @interface Reasoning
   * @description Payload untuk proses berpikir (Chain-of-Thought).
   */
  export interface Reasoning {
    /** Input teks atau prompt */
    input: string;
    /** Konteks tambahan (misal: snippet kode, dokumen) */
    context?: Array<{ id: string; content: string; type: string }>;
    /** Parameter model (misal: temperature, maxTokens) */
    parameters?: {
      temperature?: number;
      maxTokens?: number;
      stopSequences?: string[];
    };
  }
}
```

### 2.3 Lifecycle States & State Machine
Model state machine lengkap dengan hooks untuk intervensi sistem.

#### State Transition Diagram
```mermaid
stateDiagram-v2
    [*] --> INITIATED
    INITIATED --> VALIDATING: Request Received
    VALIDATING --> AUTHORIZED: Schema & Identity OK
    VALIDATING --> FAILED: Invalid Schema
    AUTHORIZED --> DISPATCHED: Policies Passed
    AUTHORIZED --> FAILED: Policy Violation
    DISPATCHED --> RUNNING: Agent Started
    RUNNING --> RETRYING: Recoverable Error
    RETRYING --> RUNNING: Backoff Complete
    RUNNING --> COMPLETED: Success
    RUNNING --> FAILED: Fatal Error / Timeout
    FAILED --> [*]
    COMPLETED --> [*]
```

```typescript
/**
 * @namespace ACP.Lifecycle
 * @description Mengelola status eksekusi agent dan transisi antar state.
 */
export namespace ACPLifecycle {
  /** Daftar status eksekusi yang didukung oleh ACP */
  export type State = 
    | "INITIATED" 
    | "VALIDATING" 
    | "AUTHORIZED" 
    | "DISPATCHED" 
    | "RUNNING" 
    | "RETRYING" 
    | "COMPLETED" 
    | "FAILED" 
    | "CANCELLED";

  /** Konteks status eksekusi saat ini dan riwayatnya */
  export interface StateContext {
    /** Status eksekusi saat ini */
    current: State;
    /** Riwayat transisi state untuk keperluan audit */
    history: StateTransition[];
  }

  /** Detail transisi dari satu state ke state lainnya */
  export interface StateTransition {
    /** State asal */
    from: State;
    /** State tujuan */
    to: State;
    /** Timestamp transisi (ISO-8601) */
    timestamp: string;
    /** Alasan transisi (misal: error message atau user action) */
    reason?: string;
    /** Pemicu transisi */
    trigger: "system" | "user" | "timeout";
  }

  /**
   * @description Hooks untuk intervensi sistem pada transisi state.
   */
  export interface LifecycleHooks {
    /** Dijalankan sebelum transisi. Jika return false, transisi dibatalkan. */
    preTransition: (from: State, to: State) => Promise<boolean>;
    /** Dijalankan setelah transisi berhasil dilakukan. */
    postTransition: (from: State, to: State) => Promise<void>;
  }
}
```

### 2.4 Policy Enforcement & RBAC
Desain Policy DSL dan hierarki role yang fleksibel untuk kontrol akses granular.

```typescript
/**
 * @namespace ACP.Security
 * @description Mengelola keamanan, otorisasi, dan privasi data.
 */
export namespace ACPSecurity {
  /**
   * @interface SecurityContext
   * @description Gabungan aturan keamanan untuk request.
   */
  export interface SecurityContext {
    /** Konteks RBAC (Role-Based Access Control) */
    readonly rbac: RBACContext;
    /** Daftar kebijakan (policies) yang berlaku */
    readonly policies: PolicyDefinition[];
    /** Tanda tangan digital untuk verifikasi integritas */
    readonly signature?: string;
  }

  /**
   * @interface RBACContext
   * @description Definisi peran dan izin aktor/agent.
   */
  export interface RBACContext {
    /** Nama peran (misal: 'admin', 'agent_executor') */
    readonly role: string;
    /** Daftar izin eksplisit (misal: ['read:data', 'execute:tool']) */
    readonly permissions: string[];
    /** Hierarki peran (parent roles) */
    readonly inheritance: string[];
    /** Batasan berbasis konteks (misal: 'ip_whitelist', 'working_hours') */
    readonly contextConstraints: Record<string, any>;
  }

  /**
   * @interface PolicyDefinition
   * @description Definisi kebijakan menggunakan DSL (Domain Specific Language).
   */
  export interface PolicyDefinition {
    /** ID Unik Kebijakan */
    readonly id: string;
    /** Efek kebijakan: Izinkan atau Tolak */
    readonly effect: "ALLOW" | "DENY";
    /** Aksi yang diatur (misal: 'fs.read', 'llm.generate') */
    readonly action: string | string[];
    /** Resource yang diatur (misal: 'path/to/file', 'api/v1/user') */
    readonly resource: string;
    /** Kondisi logis dalam format DSL string */
    readonly condition?: string;
  }

  /**
   * @interface SecurityAnnotations
   * @description Anotasi untuk menandai sensitivitas data pada properti skema.
   */
  export interface SecurityAnnotations {
    /** Apakah field ini mengandung data sensitif? */
    readonly isSensitive: boolean;
    /** Strategi penyembunyian data untuk logging/audit */
    readonly maskingStrategy?: "full" | "partial" | "hash";
    /** Algoritma enkripsi yang diwajibkan jika disimpan */
    readonly requiredEncryption?: "AES-256" | "RSA-4096";
  }
}
```

#### Contoh Anotasi Keamanan pada API (Production Pattern)
Implementasi penggunaan anotasi keamanan pada endpoint Controller.

```typescript
/**
 * @controller AgentExecutionController
 */
class AgentExecutionController {
  /**
   * @post /v2/agent/execute
   * @summary Mengeksekusi tugas agent dengan validasi keamanan berlapis.
   * @security [ "BearerAuth", "ApiKeyAuth" ]
   * @authorized [ "agent:execute" ]
   */
  async executeTask(@Body() request: ACPCore.Request) {
    // 1. Validasi Integritas Signature
    // 2. Evaluasi Policy DSL terhadap SecurityContext
    // 3. Eksekusi Task
  }
}
```

### 2.4 Multi-Environment & Config Inheritance
ACP mendukung pewarisan konfigurasi berdasarkan environment untuk meminimalkan duplikasi.

```yaml
# base-config.yaml
global:
  retry_policy:
    max_attempts: 3
    backoff: exponential
  security:
    masking: true

# prod-config.yaml
extends: base-config.yaml
environment: prod
global:
  retry_policy:
    max_attempts: 5 # Override untuk produksi
  security:
    required_encryption: AES-256
```

---

## ⚙️ 3. Operational Requirements

### 3.1 Observability & Distributed Tracing
Implementasi tracing dengan standar OpenTelemetry untuk visibilitas lintas layanan.

```typescript
/**
 * @namespace ACP.Operations
 * @description Mengelola operasional, pemantauan, dan ketahanan sistem.
 */
export namespace ACPOperations {
  /**
   * @interface OpsContext
   * @description Konteks identifikasi untuk pelacakan (tracing) terdistribusi.
   */
  export interface OpsContext {
    /** ID Jejak global (Trace ID) */
    readonly traceId: string;
    /** ID Span induk (Parent Span ID) */
    readonly parentId?: string;
    /** ID Korelasi lintas sistem */
    readonly correlationId: string;
    /** ID Span saat ini */
    readonly spanId: string;
  }

  /**
   * @interface TraceEntry
   * @description Detail entri jejak untuk satu unit kerja (span).
   */
  export interface TraceEntry {
    /** ID unik span */
    readonly spanId: string;
    /** Nama operasi (misal: 'db_query', 'agent_reasoning') */
    readonly name: string;
    /** Waktu mulai (ISO-8601) */
    readonly startTime: string;
    /** Waktu selesai (ISO-8601) */
    readonly endTime?: string;
    /** Atribut kustom untuk detail tambahan */
    readonly attributes: Record<string, any>;
    /** Daftar event internal selama span berlangsung */
    readonly events: Array<{ name: string; timestamp: string; data?: any }>;
  }

  /**
   * @interface ExecutionMetrics
   * @description Data kuantitatif mengenai penggunaan resource selama eksekusi.
   */
  export interface ExecutionMetrics {
    /** Durasi eksekusi total dalam milidetik */
    readonly durationMs: number;
    /** Persentase penggunaan CPU */
    readonly cpuUsage?: number;
    /** Penggunaan memori dalam MB */
    readonly memoryUsage?: number;
    /** Jumlah token LLM yang dikonsumsi */
    readonly tokensConsumed?: number;
  }
}
```

#### Integrasi Prometheus (Metrics Export)
Contoh implementasi metrik ACP untuk dipantau melalui Grafana.

```typescript
// Implementasi menggunakan prom-client
import { Counter, Histogram } from 'prom-client';

const agentExecutionCounter = new Counter({
  name: 'acp_agent_execution_total',
  help: 'Total jumlah eksekusi agent',
  labelNames: ['agent_type', 'tenant_id', 'status']
});

const requestDurationHistogram = new Histogram({
  name: 'acp_request_duration_seconds',
  help: 'Durasi request ACP dalam detik',
  labelNames: ['version', 'environment']
});
```

### 3.2 Retry & Escalation Policy
Mekanisme pemulihan otomatis dan eskalasi kegagalan untuk menjaga ketersediaan layanan.

```typescript
/**
 * @interface RetryPolicy
 * @description Aturan percobaan ulang otomatis untuk error yang bersifat sementara (transient).
 */
export interface RetryPolicy {
  /** Jumlah maksimum percobaan */
  readonly maxAttempts: number;
  /** Interval awal sebelum percobaan pertama (ms) */
  readonly initialInterval: number;
  /** Koefisien pengali interval (Exponential Backoff) */
  readonly backoffCoefficient: number;
  /** Interval maksimum antar percobaan (ms) */
  readonly maximumInterval: number;
  /** Daftar kode error yang tidak akan di-retry */
  readonly nonRetryableErrors: string[];
}

/**
 * @interface EscalationPolicy
 * @description Prosedur eskalasi jika retry gagal atau terjadi error kritis.
 */
export interface EscalationPolicy {
  /** Ambang batas pemicu eskalasi (misal: error rate > 5%) */
  readonly threshold: number;
  /** Tingkat keparahan insiden */
  readonly severity: "low" | "medium" | "high" | "critical";
  /** Saluran notifikasi yang digunakan */
  readonly channels: ("slack" | "pagerduty" | "email")[];
  /** Apakah eskalasi dilakukan secara otomatis oleh sistem? */
  readonly autoEscalate: boolean;
}
```

---

## 🛡️ 4. Quality Assurance & Security Constraints

### 4.1 Audit Trail & Execution Metadata
Pencatatan imutabel untuk kepatuhan (compliance) dan investigasi forensik.

```typescript
/**
 * @namespace ACP.Governance
 * @description Mengelola kepatuhan, audit, dan standarisasi error.
 */
export namespace ACPGovernance {
  /**
   * @interface ExecutionMetadata
   * @description Data pelengkap untuk keperluan audit dan integritas.
   */
  export interface ExecutionMetadata {
    /** Apakah record ini dikunci (tidak bisa diubah)? */
    readonly isImmutable: boolean;
    /** Checksum payload (SHA-256) untuk verifikasi integritas */
    readonly checksum: string;
    /** Konteks aktor (JWT atau ID User) yang memicu aksi */
    readonly actorContext: string;
    /** Tag kustom untuk pengelompokan laporan */
    readonly tags: string[];
  }

  /**
   * @interface ErrorDetail
   * @description Struktur detail error yang informatif dan terstandarisasi.
   */
  export interface ErrorDetail {
    /** Kode error unik (misal: 'ACP-4001') */
    readonly code: string;
    /** Pesan error yang dapat dibaca manusia */
    readonly message: string;
    /** Tingkat keparahan error */
    readonly severity: "fatal" | "error" | "warning";
    /** Kategori error untuk analisis statistik */
    readonly category: ErrorCategory;
    /** Panduan langkah perbaikan untuk user atau sistem */
    readonly recoveryGuidance: string;
    /** Timestamp saat error terjadi */
    readonly timestamp: string;
  }

  /** Kategori error yang didukung */
  export type ErrorCategory = 
    | "VALIDATION_ERROR" 
    | "AUTH_ERROR" 
    | "POLICY_VIOLATION" 
    | "RESOURCE_EXHAUSTED" 
    | "AGENT_TIMEOUT" 
    | "SYSTEM_ERROR";
}
```

### 4.2 Security Gating
- **Data Masking:** Field bertanda `isSensitive` wajib di-mask sebelum masuk ke log eksternal.
- **Config Signing:** Setiap perubahan konfigurasi di `ACPCore.Request` wajib ditandatangani secara kriptografis menggunakan kunci privat tenant/agent (HMAC-SHA256 atau RS256).

---

## 🔗 5. Integrasi Sistem & Monitoring

### 5.1 Adaptor & Plugins
- **Prometheus/Grafana:** Menyediakan `/metrics` endpoint dengan metrik `acp_agent_execution_count`, `acp_request_duration_seconds`, dll.
- **CI/CD Integration:** Plugin GitHub Actions untuk validasi skema ACP pada setiap PR yang mengubah logika agent.

#### Contoh GitHub Actions (Schema Validation)
Memastikan setiap perubahan pada agent mematuhi kontrak ACP.

```yaml
name: ACP Schema Validation
on:
  pull_request:
    paths:
      - 'agents/**'
      - 'schemas/**'

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install Dependencies
        run: pnpm install
      - name: Validate Agent Manifest against ACP Schema
        run: pnpm acp-cli validate ./agents/my-agent/manifest.json --schema-version 2.0.0
```

- **Swagger/OpenAPI:** Dokumentasi API dihasilkan secara otomatis dari skema TypeScript menggunakan `tsoa` atau `ts-json-schema-generator`.

### 5.2 Governance Integration Point
ACP menyediakan webhook untuk sistem tata kelola eksternal guna memverifikasi kepatuhan (compliance) secara real-time sebelum transisi state ke `AUTHORIZED`.

---

## 🧪 6. Test Cases & Validasi

### 6.1 Skenario Pengujian Wajib & Edge Cases

1.  **Schema Integrity & Versioning:**
    *   *Edge Case:* Mengirim request v1.0.0 ke endpoint v2.0.0. Sistem harus menjalankan adapter transformator secara otomatis.
    *   *Edge Case:* Payload dengan field tambahan yang tidak didefinisikan (Strict mode validation).
2.  **RBAC & Policy Edge Cases:**
    *   *Edge Case:* User dengan role `Guest` mencoba melakukan `Execution` pada resource bertanda `isSensitive`.
    *   *Edge Case:* Policy DSL dengan referensi ke variabel yang tidak ada (Graceful error handling).
    *   *Edge Case:* Konflik antara `ALLOW` dan `DENY` pada resource yang sama (Prinsip: Deny Overrides Allow).
3.  **Operational Resilience:**
    *   *Edge Case:* `InitialInterval` retry yang lebih besar dari `MaximumInterval`.
    *   *Edge Case:* Simulasi *Network Partition* pada State Manager (Redis) selama transisi state `RUNNING` ke `COMPLETED`.
4.  **Security & Privacy:**
    *   *Edge Case:* Mencoba memanipulasi `requestId` di tengah eksekusi untuk melewati audit trail.
    *   *Edge Case:* Verifikasi bahwa `checksum` gagal jika payload diubah oleh pihak ketiga tanpa signing ulang.

---

## 🏆 Kesimpulan

Rancangan ACP v2.0.0 ini memberikan fondasi yang sangat kokoh untuk operasional agent berskala enterprise. Dengan menggabungkan **Type Safety**, **Policy-as-Code**, dan **Observability-first design**, SBA-Agentic siap untuk menangani kompleksitas orkestrasi agent dengan tingkat keamanan dan reliabilitas yang tinggi.

---
**Author:** Super Agent (Meta-Cognitive Orchestrator)
**Last Updated:** 2025-12-28
