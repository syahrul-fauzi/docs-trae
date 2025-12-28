---
title: "🏗️ Agent Control Plane (ACP) Production Schema Design"
created_at: 2025-12-28
author: SBA-Agent
status: draft
---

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
 * Mengatur standarisasi request/response, versioning, dan interoperabilitas modul.
 */
export namespace ACPCore {
  /** 
   * @description Versi skema untuk menjamin backward compatibility.
   * Versi minor (x.y.z) diperlakukan sebagai non-breaking, versi major wajib melalui adapter.
   */
  export type SchemaVersion = "1.0.0" | "2.0.0" | string;
  
  /** 
   * @description Lingkungan eksekusi yang valid dengan kebijakan pewarisan config.
   */
  export type Environment = "dev" | "staging" | "prod" | "local";

  /**
   * @interface Request
   * @description Struktur pembungkus (Envelope) untuk setiap instruksi yang dikirim ke Control Plane.
   * @template T Tipe payload spesifik untuk tugas agent.
   */
  export interface Request<T = any> {
    /** 
     * @description Unique ID untuk pelacakan request (UUID v4).
     * Wajib disertakan dalam semua log dan trace.
     */
    readonly requestId: string;

    /** 
     * @description Versi skema yang digunakan oleh client. 
     * Digunakan oleh Orchestrator untuk menentukan adapter transformasi.
     */
    readonly version: SchemaVersion;

    /** 
     * @description Timestamp saat request dibuat dalam format ISO-8601 dengan presisi milidetik.
     */
    readonly timestamp: string;

    /** 
     * @description Konteks identitas pengirim (Tenant, Agent, Actor).
     */
    readonly identity: ACPIdentity.IdentityContext;

    /** 
     * @description Status lifecycle saat ini dari request.
     */
    readonly lifecycle: ACPLifecycle.StateContext;

    /** 
     * @description Aturan keamanan, RBAC, dan tanda tangan digital.
     */
    readonly security: ACPSecurity.SecurityContext;

    /** 
     * @description Opsi operasional (Distributed Tracing, Retry Policy).
     */
    readonly operations: ACPOperations.OpsContext;

    /** 
     * @description Payload data spesifik untuk tugas agent (misal: ToolCall, Reasoning).
     * Divalidasi terhadap sub-schema berdasarkan tipe agent.
     */
    readonly payload: T;

    /** 
     * @description Metadata tambahan untuk audit imutabel dan governance.
     */
    readonly metadata: ACPGovernance.ExecutionMetadata;
  }

  /**
   * @interface Response
   * @description Kontrak hasil eksekusi yang dikembalikan oleh ACP.
   * @template R Tipe hasil data yang dikembalikan.
   */
  export interface Response<R = any> {
    /** @description ID unik untuk response ini. */
    readonly responseId: string;

    /** @description Referensi ke ID request asal (Correlation). */
    readonly requestId: string;

    /** @description Status akhir eksekusi (Success, Failed, Partial). */
    readonly status: ACPGovernance.ExecutionStatus;

    /** @description Hasil data jika eksekusi berhasil. */
    readonly data?: R;

    /** @description Daftar error detail jika terjadi kegagalan atau peringatan. */
    readonly errors?: ACPGovernance.ErrorDetail[];

    /** @description Jejak eksekusi (Trace Spans) untuk observability. */
    readonly trace: ACPOperations.TraceEntry[];

    /** @description Metrik penggunaan resource (CPU, Memory, Tokens). */
    readonly metrics: ACPOperations.ExecutionMetrics;

    /** @description Tanda tangan digital ACP untuk menjamin non-repudiation. */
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
    id: z.string().uuid(),
    name: z.string(),
    tier: z.enum(["free", "pro", "enterprise"]),
    featureFlags: z.object({
      activeFlags: z.array(z.string()),
      flagMetadata: z.record(z.object({
        enabled: z.boolean(),
        variation: z.string().optional(),
        params: z.record(z.any()).optional()
      }))
    }),
    runtimeConfig: z.record(z.any())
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

/** Skema Validasi Operasional (Observability) */
const OperationsSchema = z.object({
  traceId: z.string(),
  parentId: z.string().optional(),
  correlationId: z.string(),
  spanId: z.string(),
  sampled: z.boolean()
});

/** Skema Validasi Keamanan */
const SecuritySchema = z.object({
  rbac: z.object({
    role: z.string(),
    permissions: z.array(z.string()),
    inheritance: z.array(z.string()),
    contextConstraints: z.object({
      allowedIps: z.array(z.string()).optional(),
      timeWindows: z.array(z.object({ start: z.string(), end: z.string() })).optional(),
      geoFencing: z.array(z.string()).optional()
    })
  }),
  policies: z.array(z.object({
    id: z.string(),
    priority: z.number(),
    effect: z.enum(["ALLOW", "DENY"]),
    action: z.union([z.string(), z.array(z.string())]),
    resource: z.string(),
    condition: z.string().optional()
  })),
  signature: z.string().optional(),
  keyId: z.string().optional()
});

/** Skema Validasi Utama untuk Request ACP */
export const RequestSchema = z.object({
  requestId: z.string().uuid(),
  version: z.string(), // Semver validation can be added
  timestamp: z.string().datetime({ precision: 3 }), // ISO-8601 with ms
  identity: IdentitySchema,
  lifecycle: z.object({
    current: z.string(),
    history: z.array(z.any())
  }),
  security: SecuritySchema,
  operations: OperationsSchema,
  payload: z.any(),
  metadata: z.object({
    payloadChecksum: z.string(),
    hashAlgorithm: z.enum(["sha256", "sha512"]),
    isImmutable: z.boolean(),
    timing: z.object({
      start: z.string().datetime(),
      end: z.string().datetime().optional()
    }),
    tags: z.array(z.string())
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
    /** 
     * @description Flag fitur aktif untuk tenant ini.
     * Mendukung runtime resolution tanpa redeploy.
     */
    readonly featureFlags: FeatureFlagContext;
    /** @description Konfigurasi runtime spesifik tenant. */
    readonly runtimeConfig: Record<string, any>;
  }

  /**
   * @interface FeatureFlagContext
   * @description Struktur data untuk resolusi feature flag secara dinamis.
   */
  export interface FeatureFlagContext {
    /** @description Daftar flag aktif. */
    readonly activeFlags: string[];
    /** @description Metadata untuk flag (misal: percentage rollout, targeting rules). */
    readonly flagMetadata: Record<string, {
      enabled: boolean;
      variation?: string;
      params?: Record<string, any>;
    }>;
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
 * @description Mengelola status eksekusi agent, transisi antar state, dan intervensi melalui hooks.
 * Mengikuti pola Finite State Machine (FSM).
 */
export namespace ACPLifecycle {
  /** 
   * @description Daftar status eksekusi yang didukung oleh ACP.
   */
  export type State = 
    | "INITIATED"   /** Request baru diterima dan sedang antri. */
    | "VALIDATING"  /** Sedang memvalidasi schema dan identitas. */
    | "AUTHORIZED"  /** Lulus validasi dan sedang mengevaluasi kebijakan keamanan. */
    | "DISPATCHED"  /** Kebijakan lulus, request dikirim ke Agent Pool. */
    | "RUNNING"     /** Agent sedang aktif mengeksekusi tugas. */
    | "RETRYING"    /** Terjadi error sementara, sedang menunggu backoff. */
    | "COMPLETED"   /** Tugas selesai dengan sukses. */
    | "FAILED"      /** Terjadi fatal error yang tidak bisa dipulihkan. */
    | "CANCELLED"   /** Dibatalkan oleh user atau sistem (timeout). */
    | "ESCALATED";  /** Error kritis, membutuhkan intervensi manual/admin. */

  /** 
   * @interface StateContext
   * @description Konteks status eksekusi saat ini dan riwayat lengkap transisi.
   */
  export interface StateContext {
    /** @description Status eksekusi saat ini. */
    current: State;
    /** @description Kapan status saat ini dimulai. */
    since: string;
    /** @description Riwayat transisi state untuk keperluan audit dan debugging. */
    history: StateTransition[];
  }

  /** 
   * @interface StateTransition
   * @description Detail transisi dari satu state ke state lainnya.
   */
  export interface StateTransition {
    /** @description State asal. */
    readonly from: State;
    /** @description State tujuan. */
    readonly to: State;
    /** @description Timestamp transisi (ISO-8601). */
    readonly timestamp: string;
    /** @description Alasan transisi (misal: "Validation Success", "Retry #2"). */
    readonly reason?: string;
    /** @description Pemicu transisi: sistem otomatis, aksi user, atau timeout. */
    readonly trigger: "system" | "user" | "timeout";
    /** @description Metadata tambahan terkait transisi (misal: error code). */
    readonly metadata?: Record<string, any>;
  }

  /**
   * @description Hooks untuk intervensi sistem pada transisi state.
   * Digunakan untuk logging, metrik, atau validasi tambahan sebelum pindah state.
   */
  export interface LifecycleHooks {
    /** 
     * @description Dijalankan sebelum transisi dilakukan. 
     * Jika return false, transisi akan dibatalkan dan memicu FAILED/CANCELLED.
     */
    preTransition: (from: State, to: State, context: ACPCore.Request) => Promise<boolean>;
    
    /** 
     * @description Dijalankan setelah transisi berhasil dilakukan. 
     * Digunakan untuk memicu side-effect (misal: mengirim notifikasi, update cache).
     */
    postTransition: (from: State, to: State, context: ACPCore.Request) => Promise<void>;

    /** 
     * @description Hook khusus jika terjadi error selama transisi.
     */
    onError: (error: Error, from: State, to: State) => Promise<void>;
  }
}
```

### 2.4 Policy Enforcement & RBAC
Desain Policy DSL dan hierarki role yang fleksibel untuk kontrol akses granular.

```typescript
/**
 * @namespace ACP.Security
 * @description Mengelola keamanan, otorisasi, dan privasi data menggunakan pola Policy-as-Code.
 */
export namespace ACPSecurity {
  /**
   * @interface SecurityContext
   * @description Gabungan aturan keamanan, konteks RBAC, dan tanda tangan digital.
   */
  export interface SecurityContext {
    /** @description Konteks RBAC (Role-Based Access Control). */
    readonly rbac: RBACContext;
    /** @description Daftar kebijakan (policies) dinamis yang berlaku untuk request ini. */
    readonly policies: PolicyDefinition[];
    /** @description Tanda tangan digital (HMAC-SHA256/RS256) untuk verifikasi integritas payload. */
    readonly signature?: string;
    /** @description Public key identifier yang digunakan untuk verifikasi signature. */
    readonly keyId?: string;
  }

  /**
   * @interface RBACContext
   * @description Definisi peran, izin, dan mekanisme pewarisan (inheritance).
   */
  export interface RBACContext {
    /** @description Nama peran utama (misal: 'tenant_admin', 'agent_executor'). */
    readonly role: string;
    /** @description Daftar izin eksplisit (Permissions) dalam format `service:action:resource`. */
    readonly permissions: string[];
    /** @description Hierarki peran (Parent Roles) yang izinnya diwariskan. */
    readonly inheritance: string[];
    /** 
     * @description Resolusi izin berbasis konteks (Context-aware).
     * Misal: Batasan berdasarkan IP, rentang waktu, atau lokasi geografis.
     */
    readonly contextConstraints: {
      readonly allowedIps?: string[];
      readonly timeWindows?: Array<{ start: string; end: string }>;
      readonly geoFencing?: string[];
      readonly custom?: Record<string, any>;
    };
  }

  /**
   * @interface PolicyDefinition
   * @description Definisi kebijakan menggunakan DSL (Domain Specific Language) yang dapat dievaluasi secara runtime.
   */
  export interface PolicyDefinition {
    /** @description ID Unik Kebijakan untuk audit. */
    readonly id: string;
    /** @description Prioritas evaluasi (Semakin rendah semakin tinggi prioritasnya). */
    readonly priority: number;
    /** @description Efek kebijakan: ALLOW (Izinkan) atau DENY (Tolak). DENY selalu menang (Deny Overrides Allow). */
    readonly effect: "ALLOW" | "DENY";
    /** @description Aksi yang diatur (misal: 'file:read', 'api:invoke'). */
    readonly action: string | string[];
    /** @description Resource yang diatur (misal: 'docs/*', 'user:123'). */
    readonly resource: string;
    /** 
     * @description Kondisi logis dalam format DSL string.
     * Contoh: "request.payload.amount < 1000 AND subject.mfa_enabled == true"
     */
    readonly condition?: string;
  }

  /**
   * @interface SecurityAnnotations
   * @description Anotasi untuk menandai sensitivitas data pada level skema (Field-level Security).
   */
  export interface SecurityAnnotations {
    /** @description Apakah field ini mengandung PII atau data sensitif? */
    readonly isSensitive: boolean;
    /** @description Strategi penyembunyian data untuk logging dan audit. */
    readonly maskingStrategy?: "full" | "partial" | "hash" | "none";
    /** @description Algoritma enkripsi yang diwajibkan untuk penyimpanan permanen. */
    readonly requiredEncryption?: "AES-256" | "RSA-4096";
    /** @description Level klasifikasi data (Public, Internal, Confidential, Secret). */
    readonly classification: "public" | "internal" | "confidential" | "secret";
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

### 2.5 Multi-Environment & Config Inheritance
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
 * @description Mengelola operasional, pemantauan (observability), dan ketahanan sistem (resilience).
 */
export namespace ACPOperations {
  /**
   * @interface OpsContext
   * @description Konteks identifikasi untuk pelacakan (tracing) terdistribusi dan korelasi log.
   * Mengikuti standar W3C Trace Context.
   */
  export interface OpsContext {
    /** @description ID Jejak global (Trace ID) untuk mengidentifikasi seluruh alur request. */
    readonly traceId: string;
    /** @description ID Span induk (Parent Span ID) jika request ini adalah bagian dari sub-task. */
    readonly parentId?: string;
    /** @description ID Korelasi untuk menghubungkan log di berbagai layanan (misal: Redis, Supabase). */
    readonly correlationId: string;
    /** @description ID Span saat ini untuk unit kerja yang sedang berjalan. */
    readonly spanId: string;
    /** @description Flag untuk menentukan apakah request ini harus di-sample untuk tracing. */
    readonly sampled: boolean;
  }

  /**
   * @interface TraceEntry
   * @description Detail entri jejak untuk satu unit kerja (span) dalam reasoning chain.
   */
  export interface TraceEntry {
    /** @description ID unik span. */
    readonly spanId: string;
    /** @description Nama operasi (misal: 'llm_call', 'tool_execution', 'policy_eval'). */
    readonly name: string;
    /** @description Waktu mulai dengan presisi nanodetik (ISO-8601). */
    readonly startTime: string;
    /** @description Waktu selesai dengan presisi nanodetik (ISO-8601). */
    readonly endTime?: string;
    /** @description Atribut kustom OpenTelemetry (misal: model_name, db_query). */
    readonly attributes: Record<string, string | number | boolean>;
    /** @description Daftar event internal selama span berlangsung (misal: "cache_hit", "retry_triggered"). */
    readonly events: Array<{ 
      name: string; 
      timestamp: string; 
      data?: Record<string, any> 
    }>;
    /** @description Status span: Unset, Ok, atau Error. */
    readonly status: {
      code: "UNSET" | "OK" | "ERROR";
      message?: string;
    };
  }

  /**
   * @interface ExecutionMetrics
   * @description Data kuantitatif mengenai penggunaan resource selama eksekusi tugas agent.
   */
  export interface ExecutionMetrics {
    /** @description Durasi eksekusi total dalam milidetik. */
    readonly durationMs: number;
    /** @description Penggunaan CPU rata-rata selama eksekusi (dalam cores). */
    readonly cpuUsageCores?: number;
    /** @description Penggunaan memori puncak (Peak Memory) dalam MB. */
    readonly memoryPeakMb?: number;
    /** @description Metrik LLM (jika berlaku). */
    readonly llm?: {
      /** @description Jumlah token pada input prompt. */
      readonly promptTokens: number;
      /** @description Jumlah token pada output completion. */
      readonly completionTokens: number;
      /** @description Total token yang digunakan. */
      readonly totalTokens: number;
      /** @description Estimasi biaya eksekusi dalam USD. */
      readonly estimatedCostUsd?: number;
      /** @description Nama model yang digunakan (misal: 'gpt-4', 'claude-3'). */
      readonly modelName: string;
    };
  }

  /**
   * @interface MetricExportConfig
   * @description Konfigurasi untuk mengekspor metrik ke sistem eksternal (misal: Prometheus, Grafana).
   */
  export interface MetricExportConfig {
    /** @description Endpoint tujuan ekspor metrik. */
    readonly endpoint: string;
    /** @description Interval ekspor dalam milidetik. */
    readonly intervalMs: number;
    /** @description Label tambahan untuk segmentasi (misal: region, cluster). */
    readonly labels: Record<string, string>;
    /** @description Format data ekspor (misal: 'prometheus', 'otlp', 'json'). */
    readonly format: "prometheus" | "otlp" | "json";
  }
}
```

### 3.2 Resilience & Error Handling
Mekanisme pemulihan otomatis dengan kebijakan retry yang cerdas dan eskalasi berbasis tingkat keparahan.

```typescript
/**
 * @namespace ACP.Resilience
 * @description Mengelola mekanisme ketahanan sistem termasuk retry, circuit breaker, dan eskalasi.
 */
export namespace ACPResilience {
  /**
   * @interface RetryPolicy
   * @description Kebijakan pengulangan otomatis untuk kegagalan yang dapat dipulihkan.
   */
  export interface RetryPolicy {
    /** @description Jumlah percobaan maksimal sebelum menyerah. */
    readonly maxAttempts: number;
    /** @description Strategi jeda antar percobaan. */
    readonly strategy: "fixed" | "exponential" | "linear";
    /** @description Jeda awal dalam milidetik. */
    readonly initialIntervalMs: number;
    /** @description Jeda maksimal (hanya untuk exponential) dalam milidetik. */
    readonly maxIntervalMs?: number;
    /** @description Faktor pengali untuk strategi exponential. */
    readonly multiplier?: number;
    /** @description Apakah akan menambahkan jitter (acak) untuk menghindari thundering herd? */
    readonly useJitter: boolean;
  }

  /**
   * @interface EscalationPolicy
   * @description Kebijakan eskalasi jika retry gagal atau terjadi error kritis.
   */
  export interface EscalationPolicy {
    /** @description Ambang batas (threshold) kegagalan untuk memicu eskalasi. */
    readonly failureThreshold: number;
    /** @description Tingkat keparahan minimum untuk eskalasi otomatis. */
    readonly minSeverity: "LOW" | "MEDIUM" | "HIGH" | "CRITICAL";
    /** @description Target eskalasi (misal: 'on-call-team', 'admin-notification', 'failover-node'). */
    readonly target: string;
    /** @description Aksi yang diambil saat eskalasi (misal: 'notify', 'reboot', 'switch_region'). */
    readonly action: "notify" | "restart_agent" | "isolate_tenant" | "manual_intervention";
    /** @description Timeout eskalasi sebelum dianggap gagal total (ms). */
    readonly timeoutMs: number;
  }
}
```

---

## 🏛️ 4. Governance & Audit Trail

### 4.1 Immutable Audit Trail
Pencatatan jejak audit yang tahan manipulasi untuk kepatuhan dan forensik.

```typescript
/**
 * @namespace ACP.Governance
 * @description Mengelola tata kelola, audit, metadata imutabel, dan semantik error.
 */
export namespace ACPGovernance {
  /**
   * @interface AuditLog
   * @description Entri log audit yang komprehensif dan tamper-proof.
   */
  export interface AuditLog {
    /** @description ID unik entri log audit. */
    readonly auditId: string;
    /** @description Referensi ke requestId asal. */
    readonly requestId: string;
    /** @description Waktu kejadian dengan presisi nanodetik (ISO-8601). */
    readonly timestamp: string;
    /** @description Aktor yang melakukan aksi. */
    readonly actor: ACPIdentity.ActorInfo;
    /** @description Aksi yang dilakukan (misal: 'agent.create', 'policy.update'). */
    readonly action: string;
    /** @description Resource yang menjadi target aksi. */
    readonly resource: string;
    /** @description Status hasil aksi (Success/Failure). */
    readonly outcome: "SUCCESS" | "FAILURE";
    /** @description Hash SHA-256 dari seluruh entri log untuk deteksi manipulasi. */
    readonly checksum: string;
    /** @description Metadata tambahan khusus audit. */
    readonly metadata?: Record<string, any>;
  }

  /**
   * @interface ExecutionMetadata
   * @description Metadata eksekusi yang imutabel dan menyertakan bukti integritas.
   */
  export interface ExecutionMetadata {
    /** @description Hash payload request untuk verifikasi integritas. */
    readonly payloadChecksum: string;
    /** @description Algoritma hashing yang digunakan (misal: 'sha256'). */
    readonly hashAlgorithm: "sha256" | "sha512";
    /** @description Flag yang menandai bahwa metadata ini tidak boleh diubah. */
    readonly isImmutable: boolean;
    /** @description Penanda waktu mulai dan selesai eksekusi global. */
    readonly timing: {
      readonly start: string;
      readonly end?: string;
    };
    /** @description Tag kategori untuk pelaporan dan billing. */
    readonly tags: string[];
  }

  /**
   * @type ExecutionStatus
   * @description Status akhir dari sebuah unit kerja atau request.
   */
  export type ExecutionStatus = "SUCCESS" | "FAILED" | "PARTIAL_SUCCESS" | "UNKNOWN";

  /**
   * @interface ErrorDetail
   * @description Struktur detail error dengan panduan pemulihan (Recovery Guidance).
   * Mendukung hierarki error untuk klasifikasi yang komprehensif.
   */
  export interface ErrorDetail {
    /** @description Kode error standar (misal: 'AUTH_001', 'LLM_TIMEOUT'). */
    readonly code: string;
    /** @description Kategori besar error (Hierarchy level 1). */
    readonly category: ErrorCategory;
    /** @description Sub-kategori error (Hierarchy level 2). */
    readonly subCategory?: string;
    /** @description Pesan error yang ramah manusia. */
    readonly message: string;
    /** @description Tingkat keparahan error. */
    readonly severity: "LOW" | "MEDIUM" | "HIGH" | "CRITICAL";
    /** @description Panduan langkah pemulihan untuk user atau system. */
    readonly recoveryGuidance?: {
      readonly suggestion: string;
      readonly documentationUrl?: string;
      readonly isRecoverable: boolean;
      readonly retryAction?: string;
    };
    /** @description Stack trace atau detail teknis (hanya di env non-prod). */
    readonly stack?: string;
  }

  /**
   * @type ErrorCategory
   * @description Klasifikasi utama error dalam ekosistem ACP.
   */
  export type ErrorCategory = 
    | "VALIDATION"      /** Kesalahan skema atau tipe data. */
    | "AUTHENTICATION"  /** Kesalahan identitas atau kredensial. */
    | "AUTHORIZATION"   /** Pelanggaran kebijakan (RBAC/Policy). */
    | "INFRASTRUCTURE"  /** Masalah pada Redis, Supabase, atau Network. */
    | "AGENT_LOGIC"     /** Kesalahan internal pada logika agent. */
    | "LLM_PROVIDER"    /** Kesalahan dari model eksternal (OpenAI, Anthropic). */
    | "RESOURCE_LIMIT"  /** Melebihi kuota, rate limit, atau timeout. */
    | "GOVERNANCE";     /** Pelanggaran aturan kepatuhan atau audit. */
}
```

---

## 🔒 5. Security Constraints & Integrity

### 5.1 Data Masking & Signing Implementation
Detail teknis untuk perlindungan data sensitif dan penjaminan non-repudiation.

```typescript
/**
 * @namespace ACP.Security.Internal
 * @description Detail implementasi keamanan internal.
 */
export namespace ACPSecurityInternal {
  /**
   * @interface SigningConfig
   * @description Konfigurasi untuk penandatanganan kriptografis payload.
   */
  export interface SigningConfig {
    /** @description Algoritma tanda tangan. */
    readonly algorithm: "RS256" | "HS256" | "EdDSA";
    /** @description Header yang diwajibkan masuk dalam perhitungan signature. */
    readonly signedHeaders: string[];
    /** @description Masa berlaku signature (Expiration) dalam detik. */
    readonly ttlSeconds: number;
  }

  /**
   * @function maskData
   * @description Utilitas untuk melakukan masking pada data sensitif berdasarkan strategi.
   */
  export function maskData(data: any, strategy: ACPSecurity.SecurityAnnotations["maskingStrategy"]): any {
    // Implementasi logika masking (Full, Partial, Hash)
  }
}
```

---

## 🚀 6. System Integrations

### 6.1 Adaptor & Plugins
Mekanisme integrasi dengan ekosistem monitoring dan CI/CD.

```typescript
/**
 * @namespace ACP.Integrations
 * @description Adaptor untuk sistem pihak ketiga.
 */
export namespace ACPIntegrations {
  /**
   * @interface MonitoringAdaptor
   * @description Kontrak untuk mengirim data observability ke backend monitoring.
   */
  export interface MonitoringAdaptor {
    readonly name: string;
    readonly version: string;
    sendTrace(trace: ACPOperations.TraceEntry[]): Promise<void>;
    sendMetrics(metrics: ACPOperations.ExecutionMetrics): Promise<void>;
  }

  /**
   * @interface CICDPlugin
   * @description Plugin untuk validasi skema ACP pada pipeline CI/CD.
   */
  export interface CICDPlugin {
    /** @description Memvalidasi file JSON/YAML terhadap skema ACP.Core. */
    validateSchema(filePath: string): Promise<{ isValid: boolean; errors?: string[] }>;
    /** @description Melakukan dry-run simulasi eksekusi untuk mengecek policy. */
    dryRun(request: ACPCore.Request): Promise<ACPCore.Response>;
  }

  /**
   * @interface GovernanceIntegration
   * @description Integration point untuk governance tools (misal: Sentinel, Open Policy Agent).
   * Mendukung pola Event-Driven dan Webhook.
   */
  export interface GovernanceIntegration {
    /** @description URL endpoint untuk webhook validasi kepatuhan. */
    readonly webhookUrl?: string;
    /** @description Topik event bus untuk publikasi audit trail (misal: Kafka, RabbitMQ). */
    readonly eventTopic?: string;
    /** @description Protokol komunikasi yang digunakan. */
    readonly protocol: "webhook" | "grpc" | "event_bus";
    /** @description Apakah validasi ini bersifat blocking (mencegah eksekusi jika gagal)? */
    readonly isBlocking: boolean;
    /** @description Timeout untuk resolusi governance (ms). */
    readonly timeoutMs: number;
  }
}
```
---

## 🧪 7. Test Cases & Validasi

### 7.1 Skenario Pengujian Wajib & Edge Cases

1.  **Schema Integrity & Versioning:**
    *   *Edge Case:* Mengirim request v1.0.0 ke endpoint v2.0.0. Sistem harus menjalankan adapter transformator secara otomatis.
    *   *Edge Case:* Payload dengan field tambahan yang tidak didefinisikan (Strict mode validation).
2.  **RBAC & Policy Edge Cases:**
    *   *Edge Case:* User dengan role `Guest` mencoba melakukan `Execution` pada resource bertanda `isSensitive`.
    *   *Edge Case:* Policy DSL dengan referensi ke variabel yang tidak ada (Graceful error handling).
    *   *Edge Case:* Konflik antara `ALLOW` dan `DENY` pada resource yang sama (Prinsip: Deny Overrides Allow).
3.  **Operational Resilience:**
    *   *Edge Case:* `initialIntervalMs` retry yang lebih besar dari `maxIntervalMs`.
    *   *Edge Case:* Simulasi *Network Partition* pada State Manager (Redis) selama transisi state `RUNNING` ke `COMPLETED`.
4.  **Security & Privacy:**
    *   *Edge Case:* Mencoba memanipulasi `requestId` di tengah eksekusi untuk melewati audit trail.
    *   *Edge Case:* Verifikasi bahwa `checksum` gagal jika payload diubah oleh pihak ketiga tanpa signing ulang.
5.  **Runtime Configuration & Feature Flags:**
    *   *Edge Case:* Perubahan `runtimeConfig` secara dinamis di tengah eksekusi task yang berjalan lama (State consistency).
    *   *Edge Case:* Resolusi flag fitur untuk tenant yang tidak memiliki entri metadata (Default fallback evaluation).
6.  **High-Precision Audit:**
    *   *Edge Case:* Urutan kejadian (Event Ordering) pada dua event yang terjadi dalam microsecond yang sama (Nanosecond precision check).

---

## 🏆 Kesimpulan

Rancangan ACP v2.0.0 ini memberikan fondasi yang sangat kokoh untuk operasional agent berskala enterprise. Dengan menggabungkan **Type Safety**, **Policy-as-Code**, **Observability-first design**, dan **Governance-by-default**, SBA-Agentic siap untuk menangani kompleksitas orkestrasi agent dengan tingkat keamanan, reliabilitas, dan kepatuhan yang tinggi.

---
**Author:** Super Agent (Meta-Cognitive Orchestrator)
**Last Updated:** 2025-12-28
