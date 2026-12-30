# Automan 2.0: MySQL Query, N+1, and JVM Memory Performance Audit

**Audited Commit:** `sumaiyabinterafiq97/Automan2.0@5062ef6` (`master`, Dec 13, 2026)  
**Context:** Railway MySQL stats showed **93% Table Scan Ratio** (~500K rows read in 15 min on a ~50 MB dataset) and Railway memory usage accounted for **97.5% of the monthly bill** ($16.17 of $16.59), alongside production log rate-limit drops (`500 logs/sec`).

---

## 1. Already Fixed on Latest `master` (Acknowledged)

Great progress was already merged in late October 2026:
- `V93__purchases_chassis_key.sql` + `PurchaseChassisLookupService`: Added indexed `purchases.chassis_key` and batched exact chassis token lookups.
- `V94__purchases_auction_house_norm.sql`: Added indexed `purchases.auction_house_norm`.
- `CarSearchService.kt`: Replaced `.findUnshippedCars().size` entity loads with `COUNT(p)` queries.
- `PurchaseExportService.kt` & `ShippingHistoryExportService.kt`: Switched from DOM `XSSFWorkbook` to streaming `SXSSFWorkbook`.

The sections below cover the **remaining bottlenecks still present on `master` (`5062ef6`)**.

---

## 2. Priority 1 — High-Frequency DB Queries & Unindexed Table Scans

### 2.1 Every Single API Request Hits MySQL Twice for Auth (No Session Cache)
- **Where:** `backend/src/main/kotlin/com/automan/backend/security/AuthSessionService.kt` (L329–L339)
- **Problem:** `SessionAuthFilter` calls `authSessionService.authenticate(token)` on every authenticated HTTP request. Each call executes **2 DB queries** (`authSessionRepository.findByTokenHash(...)` + `userRepository.findById(session.userId)`).
- **Fix:** Add an in-memory **Caffeine** cache (`tokenHash -> AuthPrincipal`, TTL 5 min, max 5,000 entries, ~$0 infra cost). Evict in `revoke()` and `revokeAllForUsersJoined()`.
- **Impact:** Cuts total MySQL query volume by ~50–70% immediately.

### 2.2 Correlated Subqueries + `TRIM()` Scans in Portal Queries
- **Where:** `backend/src/main/kotlin/com/automan/backend/portal/PortalReadRepository.kt` (L148–L151, L168, L201, L233, L272, L313–L314, L326)
- **Problem:**
  - `UNAMBIGUOUS_CHASSIS` runs a correlated subquery per purchase row:
    `(SELECT COUNT(other.id) FROM Purchase other WHERE TRIM(other.chassis) = TRIM(p.chassis)) = 1`
  - Dashboard and shipment queries run correlated `COUNT`s comparing `TRIM(s.chassis) = TRIM(p.chassis)` and `TRIM(l.chassis) = TRIM(p.chassis)` — wrapping columns in `TRIM()` prevents MySQL from using B-Tree indexes.
  - Consignee scoping uses `LOWER(TRIM(COALESCE(p.consignee, ''))) = LOWER(:consigneeName)` (L326), causing full table scans.
- **Fix:**
  - Reuse `p.chassisKey` (`V93`) and add indexed `chassis_key` columns to `shipping_history` and `invoice_history_line` (plus indexed `consignee_norm` or functional index on `purchases`).
  - Replace correlated subqueries with pre-aggregated `GROUP BY` / `JOIN`s.

### 2.3 Function-Wrapped Predicates Still Bypassing Indexes on Secondary Tables
- **`InvoiceHistoryLineRepository.kt` (L29, L38, L50):** `LOWER(TRIM(COALESCE(l.chassis, '')))` forces full table scan on every chassis lookup/sync.
- **`ShippingHistoryRepository.kt` (L18):** `LOWER(TRIM(sh.chassis)) IN :chassisKeys` bypasses `ux_shipping_history_chassis`.
- **`CarBrandMappingRepository.kt` (L14–L55, L81):** `UPPER(c.carBrand) = UPPER(:carBrand)` across 11 methods, plus reversed prefix match `:fullChassis LIKE CONCAT(c.chassis, '%')` (L81) which scans the entire `car_brand_mapping` table on every car autocomplete/lookup.
- **`RixoMappingRepository.kt` (L51–L56, L72–L75, L89):** `UPPER(TRIM(...))` across 4 columns.
- **`ClientMapRepository.kt` (L15) & `RixoEmailMapRepository.kt` (L13–L25):** `LOWER(TRIM(...))` on every lookup.
- **`PurchaseRixoPriceSyncService.kt` (L45):** Still calls `purchaseRepository.findByAuctionHouseIgnoreCaseTrim(auction)` — confirm it uses `V94` `auction_house_norm`.
- **Fix:** Either add normalized/functional indexes (like `V93`/`V94`), rely on MySQL's `utf8mb4_unicode_ci` case-insensitive collation with trimmed-on-write columns, and **cache small master tables in Caffeine** (`CarBrandMapping`, `RixoMapping`, `StockLocationMap`, `ShippingChargeMap`, `MasterMenu`, `RixoEmailMap`) with write-through eviction.

---

## 3. Priority 2 — Unbounded `findAll()` Calls & Per-ID N+1 Loops

### 3.1 Unbounded `findAll()` Loaded Into JVM Heap
| File & Line | Method / Pattern | Impact | Fix |
| :--- | :--- | :--- | :--- |
| `RixoHistoryService.kt:114, 126` | `enrichRows(rixoHistoryRepository.findAll())` when sorting by `rixoConfirmed` | Loads entire `rixo_history` + enriches all matching purchases in RAM just to return 1 page. | Persist/index `rixo_confirmed` state or sort in SQL with `JOIN` + `Pageable`. |
| `ShippingHistoryService.kt:37, 502` | `shippingHistoryRepository.findAll(sort)` in `deleteShippingRowsFullyCoveredByChassis` | Loads full table into heap to scan chassis strings in Kotlin. | Narrow candidates via `chassis_key` / SQL `IN` or normalized line table. |
| `InvoiceHistoryService.kt:52, 757` | `invoiceHistoryRepository.findAll(sort)` | Loads all invoice headers into RAM. | Use `Pageable` or query only matching invoice numbers via `invoice_history_line`. |
| `PurchaseService.kt:183, 261` | `purchaseRepository.findAll()` + `applyReadAdapters(...)` | Full catalog hydration in memory. | Require pagination/filters; remove unbounded fallback. |
| `PartyAccessService.kt:242, 252` | `clientRepository.findAll().take(100)` / `consigneeRepository.findAll().take(100)` | Reads entire table from MySQL just to take 100 rows. | Replace with `findAll(PageRequest.of(0, 100)).content`. |
| `EventService.kt:703-704` | `clientRepository.findAll()` + `eventRepository.findAll()` in `createDataBackup()` | Materializes all clients & ledger events as Maps in heap. | Stream JSON directly to HTTP `OutputStream` in paged chunks. |

### 3.2 Per-ID `findById()` N+1 Loops (Convert to `findAllById()`)
- **`PurchaseService.kt`**:
  - `L1161` (`unmarkBookingRequestedForPurchaseIds`)
  - `L1178` (`linkPurchasesToClient`)
  - `L1193` (`markPurchasesAsInvoiceConfirmed`)
  - `L2751` (`generateRixoPdf`)
  - `L2808` (`generateRixoTransportPdf`)
- **`RixoHistoryService.kt`**: `L710`, `L810` (`purchaseRepository.findById(id)` in loops)
- **`ShippingHistoryService.kt`**: `L578` (`shippingHistoryRepository.findById(id)` in loop)
- **`PurchaseChassisHistorySyncService.kt`**: `L54`, `L62`, `L69`, `L216` (per-item `findById()` loops across Rixo, Shipping, Invoice lines, and Invoice headers)

**Fix:** Replace all `for (id in ids) { repo.findById(id) }` loops with a single `val byId = repo.findAllById(ids.distinct()).associateBy { it.id }` + `saveAll(updated)`.

---

## 4. Priority 3 — JVM Memory & Production Logging Hotspots

### 4.1 Production SQL Logging Flood (`application-prod.yml` Gap)
- **Where:**
  - `application.yml` (L20, L24, L78–L79): `show-sql: true`, `format_sql: true`, `org.hibernate.SQL: DEBUG`, `BasicBinder: TRACE`
  - `application-docker.yml` (L21–L22, L53–L54): `format_sql: true`, `use_sql_comments: true`, `org.hibernate.SQL: DEBUG`, `BasicBinder: TRACE`
  - `application-prod.yml`: **Does not override logging levels or `format_sql`/`use_sql_comments`!**
- **Observed Impact:** Live Railway logs hit the `500 logs/sec` cap (`Messages dropped: 11942`), burning CPU, stdout buffers, and delaying startup health checks.
- **Fix:** Add explicit production overrides in `application-prod.yml`:
  ```yaml
  spring:
    jpa:
      show-sql: false
      properties:
        hibernate:
          format_sql: false
          use_sql_comments: false
  logging:
    level:
      root: INFO
      com.automan: INFO
      org.hibernate.SQL: WARN
      org.hibernate.type.descriptor.sql.BasicBinder: WARN
      org.springframework.orm.jpa: WARN
  ```

### 4.2 Full In-Memory `ByteArrayOutputStream` Buffering for Exports, ZIPs & Uploads
- **`InvoiceHistoryService.kt` (L110–L130):** Bulk invoice print generates every PDF into a `ByteArray` and buffers the entire ZIP inside a single `ByteArrayOutputStream`, then calls `out.toByteArray()` (2× peak heap!). Stream directly via Spring's `StreamingResponseBody` + `ZipOutputStream(responseOutputStream)`.
- **`PurchaseExportService.kt` (L76–L79, L117–L120) & `ShippingHistoryExportService.kt` (L77):** `SXSSFWorkbook` streams rows to temp files, but `workbook.write(ByteArrayOutputStream())` + `out.toByteArray()` still copies the full workbook twice in heap. Write directly to `StreamingResponseBody`.
- **`PurchaseMediaService.kt` (L52):** `val bytes = file.bytes` buffers the entire uploaded image (up to 10 MB) in heap before uploading to R2. Stream via `file.inputStream` (or switch to direct browser-to-R2 pre-signed PUT URLs per `AUTOMAN_ARCHITECTURE_SPEC.md`).
- **`PdfService.kt` (L131, L464, L773, L1144, L1289, L1712, L1767):** 7 methods buffer full PDFs in `ByteArrayOutputStream`. Stream directly where returned from controllers.

---

## 5. Recommended Caching Strategy (In-Memory Caffeine vs. Redis)

For a **single-replica** deployment (recommended on Railway or AWS Lightsail):
- **Use In-Memory Caffeine (`com.github.ben-manes.caffeine:caffeine`) first ($0 extra infra cost, <0.1 ms latency):**
  1. `authSessions` (`tokenHash -> AuthPrincipal`, TTL 5m, max 5,000, evict on logout/role change)
  2. Master reference tables (`carBrandMapping`, `rixoMapping`, `stockLocationMap`, `shippingChargeMap`, `masterMenu`, `rixoEmailMap`, TTL 30–60m, `@CacheEvict` on mutations)
- **Add Redis only if/when** running multiple replicas or introducing background job queues (Coolify/Lightsail phase).

---

## 6. Live Railway Production Telemetry & Database Audit (`2026-12-30`)

Collected directly via Railway MCP against `production` (`asia-southeast1-eqsg3a`, 1 replica each for `Automan2.0` and `MySQL`).

### 6.1 Billing & Resource Reality
| Metric | Live Value (`2026-12-23 → 2027-01-23`) |
| :--- | :--- |
| **Usage so far (22.4% of cycle)** | **$3.11** (projected **$7.93/mo** total usage) |
| **Current Plan & Invoices** | **Pro Plan ($20.00/mo minimum)** — last 3 invoices were `$20.00` flat |
| **`Automan2.0` RAM / CPU (7d)** | **~849 MB** steady (peak **1.55 GB** on Dec 23 deploy), **0.0017 vCPU** avg (<0.2%) |
| **`MySQL` RAM / CPU (7d)** | **~520 MB** steady, **0.0065 vCPU** avg (<1%) |
| **MySQL Buffer Pool** | Allocated **`1 GB`** (`--innodb-buffer-pool-size=1G`), **only 3.98% (42.7 MB) used** (100% cache hit ratio) |

> **Cost Note:** Consolidating to 1 replica in Singapore already reduced raw usage to **~$7.93/mo**. The $20/mo invoice is purely the Pro plan minimum (~$12/mo unused credit). Migrating *only* Automan to AWS Lightsail + Managed DB (~$25–$35/mo) would cost **more** than Railway today unless shared across multiple projects or required for Tokyo latency / PITR.

### 6.2 Live MySQL Efficiency & Schema Audit (`uptime: 68.7 days`)
- **Table Scan Ratio:** **99.28%** (`381,022,403` rows read across `14,539,652` queries; `215` full joins; `531` sort-merge passes; `4.13 GB` sent over internal network).
- **Zero Secondary Indexes on `rixo_mapping`:** `2,582` rows, `indexBytes: 0` — every lookup scans the entire table. *(Note: `purchase_vehicle_overrides` also shows `indexBytes: 0`, which is expected because `purchase_id` is its clustered InnoDB primary key.)*
- **10 Safe Redundant Duplicate Indexes Detected** (overhead on every write + wasted index space, including `2 MB` on `purchase_cost_lines` and 3 identical indexes on `clients.client_number`).

### 6.3 Ready-to-Run Flyway Migration SQL (Index Cleanup + `rixo_mapping` Indexes)
> **Important:** On `clients`, keep `uk_client_number` (unique constraint) and drop only the two extra duplicates (`client_number` and `idx_client_number`). Wrap each statement in an `information_schema.statistics` existence check (matching `V93`/`V94`) so the migration is idempotent across staging and production.

```sql
-- Drop redundant leftmost-prefix / duplicate indexes (verified via Railway audit-database)
ALTER TABLE clients             DROP INDEX client_number;                  -- covered by uk_client_number
ALTER TABLE clients             DROP INDEX idx_client_number;              -- covered by uk_client_number
ALTER TABLE events              DROP INDEX idx_event_client_id;            -- covered by idx_events_client_invoice (client_id, invoice_number)
ALTER TABLE pending_signups     DROP INDEX idx_pending_signups_token;      -- covered by verification_token
ALTER TABLE purchase_cost_lines DROP INDEX idx_pcl_purchase_id;            -- 2 MB; covered by uk_pcl_purchase_cost (purchase_id, cost_code)
ALTER TABLE purchase_media      DROP INDEX idx_purchase_media_purchase_id; -- 176 KB; covered by idx_purchase_media_purchase_sort (purchase_id, sort_order)
ALTER TABLE rixo_email_map      DROP INDEX idx_rixo_email_map_company;     -- covered by uk_rixo_email_map_company_email (rixo_company, email)
ALTER TABLE shipping_charge_map DROP INDEX idx_shipping_charge_stock;      -- covered by uk_shipping_charge_stock_cars (stock_location, cars_per_container)
ALTER TABLE stock_location_map  DROP INDEX idx_stock_location_map_stock;   -- covered by uk_stock_location_map_stock
ALTER TABLE users               DROP INDEX idx_users_email;                -- covered by email

-- Add missing secondary indexes on rixo_mapping (2,582 rows, currently 0 secondary indexes)
CREATE INDEX idx_rixo_mapping_lookup       ON rixo_mapping (stock_location(64), rixo_company(64), auction_name(64));
CREATE INDEX idx_rixo_mapping_auction_name ON rixo_mapping (auction_name(64));
```

### 6.4 Recommended Railway Config Overrides
1. **MySQL Start Command:** Reduce `--innodb-buffer-pool-size=1G` → `--innodb-buffer-pool-size=512M` (instead of `256M`). **Memory vs. Performance Tradeoff:** While active InnoDB pages are ~43 MB today, `256M` can feel tighter under bursty full-table scans, temp/change-buffer activity, and multi-table joins. `512M` still cuts the 1 GB reservation in half while preserving ample headroom for fast reads and future growth — costing only **~$0.50–$1.50/mo** more in Railway RAM than `256M` (and $0 extra on your current $20/mo Pro floor).
2. **`Automan2.0` (`application-prod.yml`):** Enforce `show-sql: false`, `format_sql: false`, `use_sql_comments: false`, `org.hibernate.SQL: WARN`, `BasicBinder: WARN` in code so prod never depends on manual Railway env overrides.
3. **`Automan2.0` Resource Caps:** Keep 1 replica in Singapore; container limits at `2 GB RAM` / `2 vCPU` with balanced `JAVA_TOOL_OPTIONS=-Xmx1024m -Xms384m -Xss512k -XX:MaxMetaspaceSize=256m` (only after streaming Excel/ZIP exports in P3).
