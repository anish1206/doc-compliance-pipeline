# 📊 Project Status Report — doc-compliance-pipeline

**Generated:** 2026-10-28 · **Branch:** `master` · **Last Commit:** `1121559` ("final changes 28-10-2026") · **Git State:** clean working tree
**Project Title:** *An Automated Hybrid Cloud Platform for Document Compliance, Asynchronous Processing, Storage Tiering, and PII Redaction*

---

## 1. Executive Summary

The project is a **hybrid cloud document-compliance pipeline** that ingests PDF documents via a web portal, asynchronously scans them for Personally Identifiable Information (PII), and routes them into a **three-tier storage model** with automatic encryption and PDF redaction. All phases of the roadmap (Phases 1–8 in `docs/main.md`) are **COMPLETED**. The codebase is clean, tested (11/11 pytest tests passing), CI-enabled, and deployable both via Docker Compose and Kubernetes (Minikube).

---

## 2. Current Architecture (as implemented)

```
Browser (HTML5/CSS3/Vanilla JS)
   │  POST /api/upload (PDF)
   ▼
Flask Web App (doc-app:v1, NodePort 30500)
   │  1. PutObject → MinIO inbox-bucket
   │  2. RPUSH job JSON → Redis queue "scan_queue"
   ▼                        (fallback: direct POST → scanner:8080 if Redis is down)
Scanner Worker (doc-scanner:v1, functions-framework + PyMuPDF, ClusterIP 8080)
   │  BLPOP scan_queue → process_file()
   │  1. GetObject inbox-bucket
   │  2. pypdf text extraction → regex + Luhn/context-validated PII scan
   │  3a. Fernet AES encrypt original → archive-bucket  (Private Vault Tier)
   │  3b. PyMuPDF coordinate redaction → public-bucket  (Public Viewing Tier)
   │  3c. Remove raw file from inbox-bucket             (Ingestion Purge)
   ▼
Google Cloud Firestore (collection: documents) ← metadata written via Firebase Admin SDK
   ▲
   └── Flask /api/documents polls Firestore for the live Audit Log dashboard
```

### Key architectural upgrade since v1: **Asynchronous decoupling via Redis**
- Uploads no longer block the user: Flask returns `200 QUEUED` immediately after enqueuing.
- The scanner runs a **daemon worker thread** (`run_worker_loop`) polling Redis via `blpop`, while still exposing the `@functions_framework.http` endpoint (`scan_document`) for direct HTTP triggers.
- **Graceful degradation:** if Redis is unreachable, Flask falls back to a synchronous direct-scanner HTTP call.
---

## 3. Component Inventory & Status

| # | Component | Location | Status | Notes |
|---|-----------|----------|--------|-------|
| 1 | Web Portal UI | `src/app/template/index.html`, `static/css/style.css`, `static/js/app.js` | ✅ Complete | Hero + upload tiles, drag-&-drop upload, live audit-log table, XSS-escaped rendering, "View / Download redacted PDF" buttons, mobile hamburger nav |
| 2 | Flask Backend API | `src/app/app.py` | ✅ Complete | Routes: `POST /api/upload`, `GET /api/view/<filename>`, `GET /api/download/<filename>`, `GET /api/documents` |
| 3 | Redis Task Queue | `docker-compose.yml`, `k8s/redis.yaml` | ✅ Complete | `redis:7-alpine`, queue name `scan_queue`, ClusterIP `redis-service:6379` |
| 4 | Serverless Scanner / Worker | `src/function/main.py` + `Dockerfile` | ✅ Complete | Functions Framework v3 (`--target=scan_document --port=8080`) **plus** background Redis worker thread; runs locally as a K8s pod, NOT deployed to GCP Cloud Functions |
| 5 | PII Detection Engine | `src/function/main.py` | ✅ Complete | 14 regex pattern classes (see §4) with Luhn checksum validation, Voter-ID prefix filter, and span-overlap deduplication |
| 6 | PDF Redaction Engine | `src/function/main.py` → `redact_pdf()` | ✅ Complete | PyMuPDF (`fitz`) burns solid black redaction boxes at PII coordinate rects; also matches space-collapsed digit runs (≥10 digits) |
| 7 | Three-Tier MinIO Storage | `terraform/main.tf` | ✅ Complete | `inbox-bucket` (private), `archive-bucket` (private, AES-256 Fernet), `public-bucket` (public-read, redacted) |
| 8 | Firestore Metadata Index | `src/function/main.py`, `secrets/firebase-key.json` | ✅ Complete | Collection `documents`; records: filename, classification, pii_detected, archive_path, public_path, redacted_filename, file_size_bytes, processed_at |
| 9 | Kubernetes Orchestration | `k8s/` | ✅ Complete | `web-app.yaml` (NodePort 30500), `scanner.yaml` (ClusterIP 8080), `redis.yaml` (ClusterIP 6379), `configmap.yaml` (env incl. `REDIS_HOST=redis-service`), `firebase-secret` mounted at `/secrets` |
| 10 | Terraform IaC | `terraform/main.tf` | ✅ Complete | Provisions 3 buckets + **2 least-privilege IAM policies**: `uploader-least-privilege` (PutObject inbox, GetObject public) and `archiver-least-privilege` (Get/Delete inbox, Put archive+public) |
| 11 | CI/CD Pipeline | `.github/workflows/ci.yml` | ✅ Complete | On push/PR to master: pytest suite → `terraform validate` → Docker builds of both images (`doc-app:ci`, `doc-scanner:ci`) |
| 12 | Unit Test Suite | `tests/test_pii.py` | ✅ **11/11 passing** (verified locally 28-10-2026) | Covers Aadhaar, PAN, credit-card Luhn pass/reject, voter-ID false-positive filtering, overlap dedup, phone, clean doc, PyMuPDF redaction verification |
| 13 | Documentation | `README.md`, `docs/main.md`, `docs/info.md`, `docs/presentation`, `src/design.md` | ✅ Complete | README mermaid diagram is v1 (see §6); `docs/main.md` is the accurate SSOT v2.0 |

---

## 4. PII Detection Engine Detail

**Pattern classes (14):** `CREDIT_CARD`, `US_SSN`, `EMAIL`, `IN_AADHAAR`, `IN_PAN`, `IN_PHONE`, `IN_UPI_ID`, `IN_PASSPORT`, `IN_VOTER_ID`, `IN_DRIVING_LICENSE`, `IN_IFSC`, `AWS_ACCESS_KEY`, `PRIVATE_KEY`, `CONFIDENTIAL_KEYWORD`.

**Validation & accuracy layers (v2 improvements):**
1. **Luhn checksum** — credit-card candidates failing Mod-10 are discarded (prevents phone/order-ID false positives).
2. **Voter-ID prefix filter** — ~100 common English words and system identifiers (`THE`, `REF`, `DOC`, `INV`, …) excluded from EPIC matches.
3. **Lookaround-hardened regexes** — Aadhaar & phone patterns use lookbehind/lookahead guards against longer digit runs.
4. **Span-overlap deduplication** — priority ranking `CREDIT_CARD > IN_AADHAAR > IN_PHONE > IN_PAN > …` ensures a 16-digit card doesn't also fire Aadhaar/phone sub-matches.

**Classification:** any validated PII match ⇒ `RESTRICTED`; otherwise `PUBLIC`.


---

## 5. Dependencies (pinned)

| Package | Web App (`src/app`) | Scanner (`src/function`) |
|---|---|---|
| flask / functions-framework | 3.0.2 | 3.5.0 |
| minio | 7.2.5 | 7.2.5 |
| firebase-admin | 6.5.0 | 6.5.0 |
| redis | 5.0.3 | 5.0.3 |
| requests | 2.31.0 | — |
| pypdf | — | 4.1.0 |
| pymupdf (fitz) | — | 1.24.1 |
| cryptography (Fernet) | — | 42.0.5 |

---

## 6. Known Issues / Technical Debt

1. **README.md is stale (v1):** its architecture diagram and text do not mention Redis, `public-bucket`, or PDF redaction. `docs/main.md` v2.0 is the accurate reference — README needs a refresh.
2. **Ephemeral encryption key:** `ENCRYPTION_KEY = Fernet.generate_key()` in `main.py` generates a **new key at every process start**. Encrypted archives become **permanently unrecoverable** after a pod restart — the key must be persisted (env var / K8s secret).
3. **README references BigQuery analytics** — no BigQuery integration exists in code.
4. **Sync-fallback bypasses queue:** if Redis is down, the direct scanner call processes inline, so a queued-then-retried job could double-process a file (no job idempotency/dedup).
5. **`__pycache__` and `.idea/` artifacts** present in the working tree; `.gitignore` only partially covers them.
6. **No authentication** on the web portal or API endpoints (acceptable for coursework/demo scope).

---

## 7. How to Run (verified command lifecycle)

```bash
# 1. Start storage + queue (+ optional full local stack)
docker compose up -d

# 2. Provision MinIO buckets + IAM policies
cd terraform && terraform apply -auto-approve && cd ..

# 3. Kubernetes cluster with all services
minikube start && kubectl apply -f k8s/

# 4. Open portal
minikube service web-app-service     # NodePort 30500

# 5. Run test suite
python -m pytest tests/ -q          # 11 passed

# Shutdown
kubectl delete -f k8s/ && minikube stop && cd terraform && terraform destroy -auto-approve && cd .. && docker compose down
```

---

## 8. Overall Status: ✅ PROJECT COMPLETE

All 8 roadmap phases are done. The pipeline delivers: async ingestion (Redis), 14-pattern validated PII detection, AES-256 private vault tiering, automated PyMuPDF redaction with a public viewing tier, Firestore-backed live audit dashboard, Terraform IaC with least-privilege IAM, and green CI. Recommended next steps: fix the ephemeral Fernet key (§6.2), refresh the README to the v2 architecture, and optionally add job idempotency.
