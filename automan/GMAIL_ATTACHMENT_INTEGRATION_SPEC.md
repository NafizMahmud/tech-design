# Automan 2.0: Automated Gmail Attachment Ingestion & Chassis Linking Spec

**System:** Automan Car Purchase & Shipping Management System  
**Stack:** Kotlin Spring Boot 3 + MySQL 8/9 + Cloudflare R2 + Gemini 2.5 Flash Vision API  
**Status:** Proposed Architecture (for Dev Team Implementation)  
**Companion Docs:** [`AUTOMAN_ARCHITECTURE_SPEC.md`](./AUTOMAN_ARCHITECTURE_SPEC.md) · [`GEMINI_IN_APP_ASSISTANT_SPEC.md`](./GEMINI_IN_APP_ASSISTANT_SPEC.md)

---

## 1. Goal & Business Workflow

Connect a dedicated client/operations Gmail inbox to Automan so a scheduled background job continuously:
1. Polls incoming emails with file attachments (Export Certificates / *Shaken*, Auction Sheets, B/Ls, Inspection Certificates, Rixo PDFs, vehicle photos).
2. Extracts the vehicle **chassis number** (and optional document type) from each attachment.
3. Stores the attachment bytes permanently in **Cloudflare R2** (reusing the existing `automan.media.r2` setup) — **not** raw Gmail URLs.
4. Links the stored document to the matching `purchases` row via the indexed `chassis_key` (`V93__purchases_chassis_key.sql`) so staff can look it up, preview it, or forward/email it to buyers, Rixo companies, or consignees.

---

## 2. End-to-End Architecture

```mermaid
flowchart TD
    Inbox["Client / Ops Gmail Inbox"] -->|"Poll every 5-15 min (@Scheduled)"| Poller["GmailIngestionJob (Spring Boot)"]
    Poller -->|"Dedup by (gmail_message_id, part_index)"| Dedup{"Already Processed?"}
    Dedup -- Yes --> Skip["Skip"]
    Dedup -- No --> Extract["Chassis Extraction Pipeline"]

    subgraph Extract ["3-Stage Chassis Extraction"]
        S1["Stage 1: Filename & Subject Regex"]
        S2["Stage 2: Local PDF Text (iText / PDFBox)"]
        S3["Stage 3: Gemini 2.5 Flash Vision OCR (Scanned PDF / Image)"]
        S1 -- Miss --> S2
        S2 -- Miss --> S3
    end

    Extract --> Normalize["Normalize with ChassisKeyNormalizer (LOWER(TRIM(chassis)))"]
    Normalize --> Lookup["PurchaseChassisLookupService -> purchases.chassis_key"]
    Lookup --> R2["Upload bytes to Cloudflare R2 (documents/{chassis}/{uuid}.{ext})"]

    R2 --> MatchCheck{"Exact 1 Purchase Match?"}
    MatchCheck -- "1 Match" --> Matched["Insert purchase_documents (status = MATCHED, purchase_id = ID)"]
    MatchCheck -- "0 Matches" --> Unmatched["Insert purchase_documents (status = UNMATCHED, purchase_id = NULL)"]
    MatchCheck -- ">1 Matches" --> Ambiguous["Insert purchase_documents (status = AMBIGUOUS, purchase_id = NULL)"]

    Unmatched --> ReviewUI["Staff 'Unmatched Documents' Inbox UI"]
    Ambiguous --> ReviewUI
    Matched --> CarView["Car Detail / Export / Forward Email UI"]
```

---

## 3. Why Store Files in Cloudflare R2 (Instead of Raw Gmail Links)

| Approach | Pros | Cons / Blockers |
| :--- | :--- | :--- |
| **Raw Gmail Attachment URL** | Zero storage used | **Breaks in production:** requires the client's Google cookie/OAuth session, cannot be opened by other staff/portal users, cannot be directly attached when forwarding PDFs, and breaks if the email is deleted. |
| **Cloudflare R2 (`R2MediaStorageService`)** | **$0 egress fees**, permanent storage, presigned 1-hour view/download URLs, backend can fetch bytes directly to attach to outbound Resend/Gmail/WhatsApp/LINE messages, already integrated in Automan. | Minor R2 storage cost (10 GB free tier; ~$0.015/GB/mo after). |

**Object Key Convention:**
```text
documents/{sanitized_chassis_or_unmatched}/{UUID}.{ext}
```
Reuse `MediaFileValidator` (extended to allow `application/pdf`, `image/jpeg`, `image/png`, `image/webp`) and `R2MediaStorageService`.

---

## 4. Connecting Gmail: IMAP vs. Gmail API

| Option | Auth Mechanism | Pros | Cons | Recommendation |
| :--- | :--- | :--- | :--- | :--- |
| **Option A: Gmail IMAP (`imaps://imap.gmail.com:993`)** | Existing `GMAIL_USERNAME` + `GMAIL_APP_PASSWORD` (JavaMail / Jakarta Mail already on classpath) | **Fastest to ship** — zero Google Cloud Console OAuth consent screen review; works immediately with App Password. | Less structured search than Gmail API; must move/flag messages via IMAP folders/flags + DB dedup table. | **Best for Phase 1 / MVP** |
| **Option B: Gmail REST API (OAuth2)** | Stored OAuth2 `refresh_token` (`gmail.modify` scope) in encrypted env/DB | Clean query syntax (`has:attachment -label:automan-processed`), atomic label tagging, webhook push (`users.watch`) possible later. | Requires Google Cloud OAuth app setup (External app requires verification if not Workspace-internal). | **Best for Phase 2 / Multi-inbox** |

### Polling Schedule & Idempotency
- Run a Spring `@Scheduled(fixedDelayString = "${automan.gmail.ingest.delay-ms:300000}")` job (default: every **5 minutes**), gated behind `automan.gmail.ingest.enabled=false` by default (safe for tests and local dev).
- Use a single-runner lock (DB row lock or Redis `SETNX` TTL lock once on Lightsail) so concurrent deployments/replicas never ingest the same email twice.
- **Idempotency key:** `UNIQUE (gmail_message_id, attachment_index)` in MySQL guarantees zero duplicate rows even if a job restarts mid-batch.

---

## 5. Three-Stage Chassis Extraction Pipeline

Avoid sending every attachment blindly to an LLM — run cheap deterministic extraction first:

1. **Stage 1 — Filename & Email Subject Regex (0 ms, $0):**
   - Scan `originalFilename` and `emailSubject` for standard Japanese chassis formats (e.g., `\b[A-Z0-9]{2,6}-[0-9]{4,8}\b`, normalized via `ChassisKeyNormalizer`).
   - Verify candidate token against `purchases.chassis_key` via `PurchaseChassisLookupService`.
2. **Stage 2 — Local PDF Text Extraction (~10 ms, $0):**
   - For `application/pdf` attachments, extract embedded text using iText (already bundled in Automan for `PdfService`) and run the same regex + DB match.
3. **Stage 3 — Gemini 2.5 Flash Vision OCR (~500 ms, <$0.001/file):**
   - Triggered only when Stage 1 & 2 find no match (scanned PDFs, photos of *Shaken*, handwritten/stamped auction sheets).
   - Request strict **Structured JSON Output** from Gemini 2.5 Flash:
     ```json
     {
       "chassis_number": "NZE161-7012345",
       "document_type": "EXPORT_CERTIFICATE | AUCTION_SHEET | BILL_OF_LADING | INSPECTION | INVOICE | OTHER",
       "confidence": 0.96,
       "notes": "Extracted from 車台番号 field"
     }
     ```
   - Never auto-link if `confidence < 0.80`; route to `UNMATCHED` for one-click staff confirmation.

---

## 6. Database Schema (`V95__purchase_documents.sql`)

```sql
CREATE TABLE IF NOT EXISTS purchase_documents (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    purchase_id BIGINT NULL,
    chassis_raw VARCHAR(100) NULL,
    chassis_key VARCHAR(100) NULL,
    document_type VARCHAR(40) NOT NULL DEFAULT 'OTHER',
    match_status VARCHAR(20) NOT NULL, -- MATCHED | UNMATCHED | AMBIGUOUS
    extraction_source VARCHAR(20) NOT NULL, -- FILENAME | SUBJECT | PDF_TEXT | GEMINI_OCR | MANUAL
    extraction_confidence DECIMAL(4,3) NULL,
    file_key VARCHAR(512) NOT NULL,
    original_name VARCHAR(255) NULL,
    content_type VARCHAR(64) NOT NULL,
    file_size INT NOT NULL,
    storage_provider VARCHAR(16) NOT NULL DEFAULT 'R2',
    gmail_message_id VARCHAR(255) NOT NULL,
    attachment_index INT NOT NULL DEFAULT 0,
    sender_email VARCHAR(255) NULL,
    email_subject VARCHAR(500) NULL,
    received_at DATETIME(6) NOT NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    deleted_at DATETIME(6) NULL,
    UNIQUE KEY uk_purchase_doc_gmail_part (gmail_message_id, attachment_index),
    KEY idx_purchase_doc_purchase_id (purchase_id),
    KEY idx_purchase_doc_chassis_key (chassis_key),
    KEY idx_purchase_doc_match_status (match_status),
    CONSTRAINT fk_purchase_doc_purchase FOREIGN KEY (purchase_id) REFERENCES purchases(id) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### Auto-Reconciliation Hook
Whenever a new purchase is created in `PurchaseService.createPurchase(...)`, check `purchase_documents WHERE match_status = 'UNMATCHED' AND chassis_key = :newChassisKey` and automatically link any pre-arrived documents to the new `purchase_id`.

---

## 7. API Endpoints & Role Enforcement (`AuthPolicy.kt`)

| Method & Path | Allowed Roles | Behavior |
| :--- | :--- | :--- |
| `GET /api/purchases/{purchaseId}/documents` | `ADMIN`, `EDITOR`, `VIEWER` | List matched documents with short-lived R2 presigned view/download URLs. |
| `GET /api/documents/unmatched` | `ADMIN`, `EDITOR` | Review queue for `UNMATCHED` / `AMBIGUOUS` attachments. |
| `PATCH /api/documents/{id}/link` | `ADMIN`, `EDITOR` | Manually link an unmatched attachment to a `purchaseId` (sets `match_status = MATCHED`). |
| `POST /api/documents/{id}/forward` | `ADMIN`, `EDITOR` | Email the R2 attachment to a client/consignee/Rixo email via existing mail service. |
| `DELETE /api/documents/{id}` | `ADMIN`, `EDITOR` | Soft-delete (`deleted_at = NOW()`). |
| `GET /api/portal/client/purchases/{id}/documents` | `CLIENT` *(optional Phase 2)* | Strictly filtered to buyer-safe `document_type`s (e.g., `BILL_OF_LADING`, `EXPORT_CERTIFICATE` — never internal supplier/auction invoices). |

---

## 8. Security & Guardrails
- **Sender Allowlist (optional config):** Support `automan.gmail.ingest.allowed-senders` or subject/label filter so newsletters/spam with PDFs are ignored.
- **Attachment Size & Type Limits:** Reject files > 15 MB or non-whitelisted MIME types (validate magic bytes like `MediaFileValidator`, not just extensions).
- **Stream Uploads, Don't Buffer Huge Arrays:** Stream attachment `InputStream` to a temp file or bounded stream when uploading to R2 to avoid JVM heap spikes.
- **Never Lose an Attachment:** Always store the file in R2 and insert the DB row (as `UNMATCHED` if chassis lookup fails) before marking the email as processed.
