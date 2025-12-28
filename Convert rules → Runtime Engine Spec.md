---
id: docs.trae.runtime_engine_spec
version: 1.5.0
author: Super Agent
status: active
scope: global
tags: [typescript, runtime-engine, rules, specification, design-patterns]
---

# 📘 Convert `.trae/rules` → Runtime Engine Spec (TypeScript)

## 📌 Daftar Isi
- [1. Arsitektur Sistem & Pola Desain](#️-1-arsitektur-sistem--pola-desain)
  - [1.1 Pola Desain Utama](#11-pola-desain-utama-core-design-patterns)
  - [1.2 Diagram Komponen Internal](#12-diagram-komponen-internal)
  - [1.3 Alur Data (Execution Flow)](#13-alur-data-execution-flow)
- [2. Spesifikasi Teknis & Interface](#-2-spesifikasi-teknis--interface)
  - [2.1 Interface Generik](#21-interface-generik-generics--type-safety)
  - [2.2 Evaluasi Logika Kompleks](#22-evaluasi-logika-kompleks-logic-mapping)
  - [2.3 Validasi Skema (AJV Implementation)](#23-validasi-skema-ajv-implementation)
- [3. Mekanisme Runtime & Resilience](#️-3-mekanisme-runtime--resilience)
  - [3.1 Implementasi Circuit Breaker](#31-implementasi-circuit-breaker)
- [4. Extensibility & State Management](#️-4-extensibility--state-management)
  - [4.1 Mekanisme Plugin](#41-mekanisme-plugin-custom-triggersactions)
  - [4.2 State Management (Persistence)](#42-state-management-persistence)
- [5. Daftar Aturan & Mapping Handler](#-5-daftar-aturan--mapping-handler)
- [6. Integrasi Orchestrator & Keamanan](#️-6-integrasi-orchestrator--keamanan)
- [7. Strategi Pengujian & Metrik](#-7-strategi-pengujian--metrik)
- [8. Kesimpulan](#-8-kesimpulan)

---

Dokumen ini mendefinisikan **spesifikasi teknis, pola desain, dan mekanisme runtime** untuk mengonversi aturan berbasis YAML di `.trae/rules/` menjadi sistem eksekusi yang deterministic, scalable, dan type-safe menggunakan TypeScript.

## 📝 Daftar Perubahan (Changelog)

| Versi | Tanggal    | Penulis      | Perubahan Utama                                                                 |
| ----- | ---------- | ------------ | ------------------------------------------------------------------------------- |
| 1.0.0 | 2025-12-28 | Engine Team  | Inisialisasi draf awal.                                                        |
| 1.1.0 | 2025-12-28 | Super Agent  | Penambahan diagram arsitektur, interface lengkap, dan mekanisme error handling. |
| 1.2.0 | 2025-12-28 | Super Agent  | Pola desain (Command/Strategy), Circuit Breaker, State Management, dan Extensibility. |
| 1.3.0 | 2025-12-28 | Super Agent  | Penambahan diagram alur data (Sequence), detail AJV Validation, dan optimasi struktur. |
| 1.4.0 | 2025-12-28 | Super Agent  | Integrasi Orchestrator, Nested Logic Evaluator, Batch Processing, dan Security Guardrails. |
| 1.5.0 | 2025-12-28 | Super Agent  | Ekspansi pemetaan aturan (Billing, Workspace, Logging), Strategy Pattern untuk Error Handling, dan Batch Processing detail. |

---

## 🏗️ 1. Arsitektur Sistem & Pola Desain

Runtime Engine SBA-Agentic dirancang menggunakan prinsip **Clean Architecture** dan beberapa pola desain klasik untuk fleksibilitas maksimal.

### 1.1 Pola Desain Utama (Core Design Patterns)

1.  **Command Pattern**: Setiap `action` dalam rule dikonversi menjadi objek Command yang memiliki metode `execute()`. Ini memisahkan pemicu aksi dari logika implementasinya.
2.  **Strategy Pattern**: Digunakan untuk evaluasi kondisi (`ConditionEvaluator`) dan strategi penanganan error. Engine dapat mengganti strategi runtime tanpa mengubah kode inti.
3.  **State Pattern**: Mengelola siklus hidup eksekusi (Pending, Running, Succeeded, Failed, Retrying).
4.  **Circuit Breaker Pattern**: Melindungi sistem dari kegagalan berantai (*cascading failures*) saat memanggil API pihak ketiga atau tool internal yang tidak responsif.

### 1.2 Diagram Komponen Internal

```mermaid
graph TD
    subgraph "Rule Engine Core"
        RE[Rule Engine] --> LE[Logic Evaluator]
        RE --> AD[Action Dispatcher]
        RE --> SM[State Manager]
    end

    subgraph "Resilience Layer"
        AD --> CB[Circuit Breaker]
        CB --> RT[Retry Strategy]
    end

    subgraph "Plugin System"
        AD --> TR[Tool Registry]
        TR --> H1[Auth Handler]
        TR --> H2[Agent Handler]
        TR --> H3[Validation Handler]
    end

    subgraph "External Integration"
        H1 --> Clerk[Clerk Auth]
        H2 --> LLM[External LLM]
        H3 --> DB[(PostgreSQL)]
    end
```

### 1.3 Alur Data (Execution Flow)

Diagram berikut menunjukkan bagaimana permintaan dari pengguna diproses melalui Engine hingga menghasilkan output yang terverifikasi.

```mermaid
sequenceDiagram
    participant U as User/Client
    participant RE as Rule Engine
    participant LE as Logic Evaluator
    participant AD as Action Dispatcher
    participant TR as Tool Registry
    participant CB as Circuit Breaker

    U->>RE: Kirim Event Payload
    RE->>LE: Validasi Kondisi (AND/OR/NOT)
    alt Kondisi Terpenuhi
        LE-->>RE: Match Found
        RE->>AD: Dispatch Actions
        loop Per Action in Rule
            AD->>CB: Execute with Protection
            CB->>TR: Panggil Handler (TypeScript)
            TR-->>CB: Hasil Eksekusi
            CB-->>AD: Hasil Aman
        end
        AD-->>RE: Semua Aksi Selesai
        RE-->>U: Respon Sukses
    else Kondisi Tidak Terpenuhi
        LE-->>RE: No Match
        RE-->>U: Skip / No Action
    end
```

### 1.4 Mekanisme Batch Processing

Untuk meningkatkan efisiensi saat memproses banyak event atau aksi, engine mendukung eksekusi batch.

- **Parallel Execution**: Aksi yang tidak memiliki ketergantungan data dijalankan secara paralel menggunakan `Promise.all()`.
- **Sequential Execution**: Aksi yang bergantung pada hasil aksi sebelumnya dijalankan secara berurutan.
- **Throttling**: Membatasi jumlah eksekusi simultan untuk menghindari *resource exhaustion*.

```typescript
export class BatchProcessor {
  static async execute(actions: IActionCommand[], context: IExecutionContext) {
    // Kelompokkan aksi berdasarkan ketergantungan (jika ada)
    // Untuk saat ini, asumsikan eksekusi paralel untuk performa
    return Promise.all(actions.map(action => action.execute(context)));
  }
}
```

---

## 📋 2. Spesifikasi Teknis & Interface

### 2.1 Interface Generik (Generics & Type Safety)

Gunakan Generic untuk memastikan payload dan context sinkron dengan handler yang dipanggil.

```typescript
/**
 * Konteks Eksekusi yang diperkaya.
 */
export interface IExecutionContext<T = any> {
  tenantId: string;
  traceId: string;
  userId?: string;
  payload: T;
  state: Record<string, any>; // Persistent state across actions
  metadata: Record<string, any>;
}

/**
 * Handler untuk aksi spesifik.
 */
export type ActionHandler<P = any, R = any> = (
  params: P,
  context: IExecutionContext
) => Promise<R>;

/**
 * Kontrak Action Command.
 */
export interface IActionCommand {
  type: string;
  execute(context: IExecutionContext): Promise<any>;
}
```

### 2.2 Evaluasi Logika Kompleks (Logic Mapping)

Engine mendukung operator logika bersarang untuk kondisi trigger.

| Operator | Deskripsi | Contoh YAML |
| :--- | :--- | :--- |
| `and` | Semua kondisi harus benar (Default) | `- field: A, op: exists` |
| `or` | Salah satu kondisi harus benar | `or: [{field: A}, {field: B}]` |
| `not` | Membalikkan hasil kondisi | `not: {field: A, op: eq, val: X}` |

### 2.4 Evaluasi Logika Bersarang (Nested Logic Evaluator)

Engine menggunakan rekursi untuk mengevaluasi ekspresi logika yang kompleks.

```typescript
export class LogicEvaluator {
  static evaluate(condition: any, context: IExecutionContext): boolean {
    if (condition.and) {
      return condition.and.every((c: any) => this.evaluate(c, context));
    }
    if (condition.or) {
      return condition.or.some((c: any) => this.evaluate(c, context));
    }
    if (condition.not) {
      return !this.evaluate(condition.not, context);
    }

    // Evaluasi kondisi atomik (field, operator, value)
    const value = _.get(context, condition.field);
    return this.compare(value, condition.operator, condition.value);
  }

  private static compare(actual: any, operator: string, expected: any): boolean {
    switch (operator) {
      case 'exists': return actual !== undefined;
      case 'equals': return actual === expected;
      case 'in': return expected.includes(actual);
      case 'gt': return actual > expected;
      default: return false;
    }
  }
}
```

### 2.3 Validasi Skema (AJV Implementation)

Untuk memastikan payload input dan output sesuai dengan kontrak yang didefinisikan dalam YAML, engine menggunakan library `ajv`.

```typescript
import Ajv from "ajv";

const ajv = new Ajv({ allErrors: true });

export class SchemaValidator {
  static validate(schema: object, data: any) {
    const validate = ajv.compile(schema);
    const valid = validate(data);
    if (!valid) {
      throw new Error(`Validation failed: ${ajv.errorsText(validate.errors)}`);
    }
    return true;
  }
}
```

---

## ⚙️ 3. Mekanisme Runtime & Resilience

### 3.1 Implementasi Circuit Breaker

Circuit Breaker mencegah pemanggilan berulang ke layanan yang sedang *down*.

```typescript
export enum CBState { CLOSED, OPEN, HALF_OPEN }

export class CircuitBreaker {
  private state: CBState = CBState.CLOSED;
  private failures = 0;
  private lastFailureTime?: number;

  constructor(
    private threshold: number = 5,
    private timeout: number = 30000
  ) {}

  async execute<T>(action: () => Promise<T>): Promise<T> {
    if (this.state === CBState.OPEN) {
      if (Date.now() - (this.lastFailureTime || 0) > this.timeout) {
        this.state = CBState.HALF_OPEN;
      } else {
        throw new Error("Circuit is OPEN - Fail Fast");
      }
    }

    try {
      const result = await action();
      this.reset();
      return result;
    } catch (error) {
      this.recordFailure();
      throw error;
    }
  }

  private recordFailure() {
    this.failures++;
    if (this.failures >= this.threshold) {
      this.state = CBState.OPEN;
      this.lastFailureTime = Date.now();
    }
  }

  private reset() {
    this.failures = 0;
    this.state = CBState.CLOSED;
  }
}

### 3.2 Strategy Pattern for Error Handling

Engine mengimplementasikan berbagai strategi penanganan kesalahan berdasarkan definisi dalam YAML.

| Strategi | Deskripsi | Implementasi TypeScript |
| :--- | :--- | :--- |
| `fail_fast` | Berhenti segera dan lempar error. | `throw error` |
| `fail_safe` | Log kesalahan dan lanjutkan ke aksi berikutnya. | `logger.warn(error); return;` |
| `retry` | Coba lagi aksi dengan exponential backoff. | `await retryStrategy.execute(action)` |

```typescript
export interface IErrorStrategy {
  handle(error: any, context: IExecutionContext): Promise<void>;
}

export class FailFastStrategy implements IErrorStrategy {
  async handle(error: any) { throw error; }
}

export class FailSafeStrategy implements IErrorStrategy {
  async handle(error: any) { console.warn(error); }
}
```

---

## 🏗️ 4. Extensibility & State Management

### 4.1 Mekanisme Plugin (Custom Triggers/Actions)

Engine bersifat terbuka untuk ekstensi tanpa modifikasi kode inti melalui `PluginManager`.

```typescript
engine.use(new SlackNotificationPlugin());
engine.use(new CustomDatabaseTrigger());
```

### 4.2 State Management (Persistence)

State antar aksi disimpan di Redis untuk mendukung eksekusi asinkron jangka panjang.

- **Ephemeral State**: Hanya ada selama satu siklus eksekusi rule.
- **Persistent State**: Disimpan per `traceId` atau `tenantId` untuk referensi aksi selanjutnya.

---

## 📊 5. Daftar Aturan & Mapping Handler

Berdasarkan analisis file di `docs/04-rules/`:

| Rule ID | Kategori | Handler Utama | Strategi Resilience |
| :--- | :--- | :--- | :--- |
| `core.authentication.global` | Security | `validateClerkSession` | Fail Fast + Alert |
| `business.agent.execution_flow`| Agentic | `verifyReasoningChain` | Retry + Human Escalation |
| `validation.input.schema_check`| Safety | `validateJsonSchema` | Fail Fast |
| `validation.security.robust_guardrails` | Safety | `scanForPiiLeakage` | Deny + Audit Log |
| `validation.output.contract` | Safety | `crossCheckKnowledgeBase` | Fail Safe |
| `sba.core.meta_cognitive_governance` | Governance | `detectReasoningDrift` | Self-Correction |
| `core.authorization.zero_trust` | Security | `verifyIdentity` | Fail Fast |
| `core.logging.standard` | Core | `structuredLog` | Fail Safe |
| `core.error_handling.taxonomy` | Core | `classifyError` | Fail Safe |
| `business.workspace.management` | Business | `validateWorkspaceQuota` | Fail Safe |
| `business.billing.quota_enforcement` | Business | `enforceQuotaLimits` | Fail Fast |
| `business.knowledge.access_policy` | Business | `filterByCollectionAccess` | Fail Safe |

---

## 🏗️ 6. Integrasi Orchestrator & Keamanan

### 6.1 Orchestrator Engine Context

Runtime engine ini dirancang untuk diintegrasikan ke dalam `Orchestrator Engine` sebagai komponen pengambilan keputusan utama.

```typescript
export class Orchestrator {
  private engine = new AdvancedRuleEngine();

  async processTask(payload: any) {
    const context = this.createContext(payload);
    
    // Step 1: Analysis Rule
    await this.engine.executeRule('business.agent.analysis', context);
    
    // Step 2: Planning & Execution
    await this.engine.executeRule('business.agent.execution_flow', context);
    
    // Step 3: Meta-Cognitive Review
    await this.engine.executeRule('sba.core.meta_cognitive_governance', context);
  }
}
```

### 6.2 Security Guardrails (PII & Injection)

Menggunakan rule `validation.security.robust_guardrails` untuk memfilter output sebelum dikirim ke user.

```typescript
export class SecurityGuard {
  static async sanitize(content: string): Promise<string> {
    const hasPII = await PiiScanner.detect(content);
    if (hasPII) {
      return PiiScanner.mask(content);
    }
    return content;
  }
}
```

```typescript
export class AdvancedRuleEngine {
  private cb = new CircuitBreaker();

  async executeAction(action: IRuleAction, context: IExecutionContext) {
    const handler = ToolRegistry.get(action.type);
    
    return await this.cb.execute(async () => {
      try {
        const result = await handler(action.params, context);
        await this.handleSuccess(action.on_success, result, context);
      } catch (error) {
        await this.handleFailure(action.on_failure, error, context);
      }
    });
  }

  private async handleFailure(strategy: string, error: any, context: IExecutionContext) {
    // Implementasi fail_fast, retry, atau ignore
    if (strategy === 'retry') {
      return await RT.exponentialBackoff(() => this.executeAction(action, context));
    }
    throw error;
  }
}

---

## 🧪 7. Strategi Pengujian & Metrik

### 7.1 Unit Testing untuk Aturan (Rule Testing)

Setiap file YAML harus memiliki test suite pendamping untuk memverifikasi logika trigger dan action.

```typescript
describe('Authentication Rule', () => {
  const engine = new AdvancedRuleEngine();

  it('should deny access if authorization header is missing', async () => {
    const context = createMockContext({ headers: {} });
    await engine.executeRule('core.authentication.global', context);
    expect(context.state.access).toBe('denied');
  });
});
```

### 7.2 Metrik Kualitas & Performa

Sesuai dengan `PROJECT_RULES.md`, engine wajib mencatat metrik berikut:

1.  **Rule Execution Latency**: Waktu yang dibutuhkan untuk evaluasi dan eksekusi aksi.
2.  **Rule Hit/Miss Ratio**: Memantau efektivitas pemicu (trigger).
3.  **Circuit Breaker State**: Memantau kesehatan integrasi pihak ketiga.
4.  **Memory Usage per Trace**: Skalabilitas penggunaan state di Redis.

---

## 🏁 8. Kesimpulan

Spesifikasi v1.5.0 memberikan fondasi yang kuat untuk membangun runtime engine yang tidak hanya menjalankan aturan, tetapi juga menjamin stabilitas sistem SBA-Agentic melalui pola desain yang teruji, mekanisme *resilience* tingkat lanjut, dan integrasi erat dengan Orchestrator Engine.

**Referensi:**
- [Circuit Breaker Pattern - Martin Fowler](https://martinfowler.com/bliki/CircuitBreaker.html)
- [Clean Architecture - Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [PROJECT_RULES.md](file:///home/inbox/smart-ai/sba-agentic/docs/04-rules/PROJECT_RULES.md)
