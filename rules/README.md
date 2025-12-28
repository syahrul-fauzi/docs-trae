---
title: "SBA-Agentic Rules Index"
created_at: 2025-12-28
author: SBA-Agent
status: draft
---

# SBA-Agentic Rules Index

Selamat datang di repositori aturan proyek **SBA-Agentic**. Folder ini berisi seluruh pedoman, batasan, dan standar yang mengatur perilaku agen AI dan pengembangan sistem.

## 📖 Dokumen Utama
- **[PROJECT_RULES.md](./project_rules.md)**: Otoritas pusat untuk seluruh aturan proyek, arsitektur, dan prosedur operasional (Versi Terbaru: v1.4.0).

## 📁 Struktur Folder
- **[core/](./core/)**: Aturan inti sistem yang bersifat global (Autentikasi, Logging, dll).
- **[business_logic/](./business_logic/)**: Aturan spesifik domain bisnis dan isolasi tenant.
- **[validation/](./validation/)**: Skema validasi input/output dan guardrail keamanan.
- **[templates/](./templates/)**: Template standar untuk membuat aturan baru.

## 🛠️ Cara Menggunakan
Setiap kali Anda membuat fitur baru atau mendefinisikan perilaku agent baru:
1. Gunakan template dari `templates/`.
2. Simpan di folder yang sesuai (`core`, `business_logic`, atau `validation`).
3. Pastikan metadata terisi dengan benar.
4. Lakukan verifikasi terhadap `PROJECT_RULES.md`.

---
*Dikelola secara otomatis oleh SBA-Agentic Governance System.*
