# Comprehensive Codebase Improvement Proposals
**Project:** SPT Downloader (`punzer4-code/spt-downloader`)  
**Date:** December 9, 2026  
**Status:** Proposed Action Plan  

---

## Executive Summary

This document provides a comprehensive technical roadmap for enhancing the architecture, performance, resilience, security, user experience, and developer workflows of **SPT Downloader**. The 18 proposals outlined below are categorized into six core domains.

---

## Table of Contents
1. [Category A: Architecture & Code Modularity](#category-a-architecture--code-modularity)
   - [1. Decompose Monolithic Modules into Focused Domain Packages](#1-decompose-monolithic-modules-into-focused-domain-packages)
   - [2. Transition from Loose Dictionaries to Strongly-Typed Data Models](#2-transition-from-loose-dictionaries-to-strongly-typed-data-models)
   - [3. Unified Navigation & Extraction Interface across DOM and JSON-Hybrid Modes](#3-unified-navigation--extraction-interface-across-dom-and-json-hybrid-modes)
2. [Category B: Performance & Memory Optimization](#category-b-performance--memory-optimization)
   - [4. Streaming JSON Processing and Chunked Excel Generation](#4-streaming-json-processing-and-chunked-excel-generation)
   - [5. Concurrent Batch Acquisition for Independent Attachments & MPN References](#5-concurrent-batch-acquisition-for-independent-attachments--mpn-references)
   - [6. Browser Context Warm-Up & Instance Pooling](#6-browser-context-warm-up--instance-pooling)
3. [Category C: Resilience, Network Reliability & Error Handling](#category-c-resilience-network-reliability--error-handling)
   - [7. Centralized Retry Policy with Exponential Backoff and Jitter](#7-centralized-retry-policy-with-exponential-backoff-and-jitter)
   - [8. Standardized Domain Exception Hierarchy](#8-standardized-domain-exception-hierarchy)
   - [9. Robust Transactional Publication on Windows File System Locks](#9-robust-transactional-publication-on-windows-file-system-locks)
4. [Category D: Security, Privacy & Data Integrity](#category-d-security-privacy--data-integrity)
   - [10. Automated PII and Secret Redaction Filter in Diagnostics & Debug Logs](#10-automated-pii-and-secret-redaction-filter-in-diagnostics--debug-logs)
   - [11. Cryptographic Checksum Verification for Exported Artifacts](#11-cryptographic-checksum-verification-for-exported-artifacts)
   - [12. CSV and Excel Formula Injection (CSV Injection) Sanitization Guard](#12-csv-and-excel-formula-injection-csv-injection-sanitization-guard)
5. [Category E: Desktop GUI (Tkinter) & User Experience](#category-e-desktop-gui-tkinter--user-experience)
   - [13. Thread-Safe UI State Machine with Async Queue Dispatching](#13-thread-safe-ui-state-machine-with-async-queue-dispatching)
   - [14. Granular Download Progress & Throughput Metrics](#14-granular-download-progress--throughput-metrics)
   - [15. Per-Monitor High-DPI Scaling & Dark Mode Support for Windows 10/11](#15-per-monitor-high-dpi-scaling--dark-mode-support-for-windows-1011)
6. [Category F: Testing, CI/CD & Developer Experience](#category-f-testing-cicd--developer-experience)
   - [16. Environment-Agnostic Headless Browser Fixture for Cross-Platform CI](#16-environment-agnostic-headless-browser-fixture-for-cross-platform-ci)
   - [17. Dynamic CI Test Sharding & Runtime Balancing](#17-dynamic-ci-test-sharding--runtime-balancing)
   - [18. Coretax DOM & API Schema Drift Detection Tests](#18-coretax-dom--api-schema-drift-detection-tests)

---

## Category A: Architecture & Code Modularity

### 1. Decompose Monolithic Modules into Focused Domain Packages
* **Target Files:** `coretax_corporate_projection.py` (8,170 lines), `coretax_browser.py` (4,342 lines), `coretax_corporate.py` (2,643 lines), `spt_desktop/app.py` (2,028 lines).
* **Problem:** Monolithic files create steep cognitive overhead, slow IDE static analysis, and increase the likelihood of merge conflicts during parallel development.
* **Proposal:**
  * Split `coretax_corporate_projection.py` into a package `spt_downloader/projections/corporate/` with modules:
    * `induk.py`: Main return sheet fields and formulas.
    * `lampiran_1_6.py`: Appendices I through VI.
    * `lampiran_7_11.py`: Appendices VII through XI-D, including DER (Debt-to-Equity Ratio) and transfer pricing bindings.
  * Extract DOM locators and CSS/XPath selectors from `coretax_browser.py` into dedicated descriptor registries (`spt_downloader/locators/`).
  * Modularize `spt_desktop/app.py` by separating UI views (`views/settings_dialog.py`, `views/main_window.py`, `views/tools_dialog.py`) from controller/event logic.
* **Impact:** Reduced blast radius of code edits, improved code discoverability, and cleaner unit test isolation.

---

### 2. Transition from Loose Dictionaries to Strongly-Typed Data Models
* **Target Files:** `coretax.py`, `coretax_json_capture.py`, `spt_desktop/worker.py`, `spt_desktop/events.py`.
* **Problem:** Data payloads (`run`, `records`, `manifest`, `invoice_row`, `job_event`) are passed around as raw dictionaries (`dict[str, Any]`), making key mismatches and type coercion bugs detectable only at runtime.
* **Proposal:**
  * Define strongly-typed models using `@dataclass(frozen=True, slots=True)` or `typing.TypedDict`:
    ```python
    @dataclass(frozen=True, slots=True)
    class ReturnMetadata:
        npwp: str
        year: int
        taxpayer_name: str
        tax_type: str
        period: str
        amendment: int
        status: str
        raw_id: str
    ```
  * Enforce schema parsing at boundary ingress (API response, intercepted JSON, CLI parameters, worker IPC).
* **Impact:** Static type checkers (`mypy`, `pyright`, `ruff`) can catch schema mismatches before execution; self-documenting data contracts.

---

### 3. Unified Navigation & Extraction Interface across DOM and JSON-Hybrid Modes
* **Target Files:** `coretax_corporate.py`, `coretax_json_capture.py`, `coretax_pph21.py`, `coretax_detail_source.py`.
* **Problem:** DOM scraping and JSON-hybrid intercepting use disparate traversal, caching, and recovery mechanisms despite producing identical final Excel structures.
* **Proposal:**
  * Implement an abstract base class `BaseExtractor`:
    ```python
    class BaseExtractor(ABC):
        @abstractmethod
        def extract_induk(self, context: CaptureContext) -> IndukData: ...
        @abstractmethod
        def extract_appendices(self, context: CaptureContext) -> list[AppendixData]: ...
    ```
  * Implement `DomExtractor` and `JsonHybridExtractor` adhering to this contract, with `FallbackExtractor` transparently falling back from JSON to DOM if an intercepted packet is incomplete or malformed.
* **Impact:** Eliminates dual-maintenance bugs and simplifies testing fallback behavior.

---

## Category B: Performance & Memory Optimization

### 4. Streaming JSON Processing and Chunked Excel Generation
* **Target Files:** `coretax_json.py`, `coretax_exporter.py`, `spt_desktop/faktur_excel.py`.
* **Problem:** Building massive `openpyxl` workbooks for multi-month e-Faktur or corporate returns loads all rows into memory simultaneously, spiking RAM consumption to several hundred megabytes on client machines.
* **Proposal:**
  * Utilize `ijson` for iterative streaming deserialization of large intercepted JSON arrays without loading full documents into heap memory.
  * Use `openpyxl` in `write_only=True` mode with row generators to stream rows directly to disk.
* **Impact:** Reduces memory footprint by up to 75% for large datasets (10,000+ invoice rows), preventing out-of-memory crashes on constrained client machines.

---

### 5. Concurrent Batch Acquisition for Independent Attachments & MPN References
* **Target Files:** `coretax_attachments.py`, `coretax_financial_post.py`, `coretax_mpn.py`.
* **Problem:** PDF financial reports, audited statements, and MPN references are currently downloaded sequentially, bottlenecking total job duration on network round-trips.
* **Proposal:**
  * Utilize concurrent worker pools (or `asyncio` / Playwright `APIRequestContext`) to fetch independent read-only attachment URLs and MPN billing receipts concurrently with bounded concurrency (e.g., max 3-4 parallel downloads).
  * Enforce per-file timeout and isolated failure recovery so one slow or missing attachment does not stall the entire batch.
* **Impact:** 40%–60% reduction in total download time for filings with multiple heavy attachments.

---

### 6. Browser Context Warm-Up & Instance Pooling
* **Target Files:** `spt_desktop/auth.py`, `spt_desktop/worker.py`.
* **Problem:** Repeatedly spawning and terminating Chromium instances for pre-flight auth checks, Faktur downloads, and SPT views introduces multi-second process launch overhead.
* **Proposal:**
  * Establish an owned browser session pool that preserves an active Chromium process while creating lightweight, ephemeral browser contexts (`new_context()`) per task.
  * Securely flush storage state and cookies between context cycles.
* **Impact:** Eliminates 2–4 seconds of startup latency per sub-operation.

---

## Category C: Resilience, Network Reliability & Error Handling

### 7. Centralized Retry Policy with Exponential Backoff and Jitter
* **Target Files:** `coretax_browser.py`, `spt_desktop/faktur.py`, `spt_desktop/worker.py`.
* **Problem:** Transient network drops or DJP intranet HTTP 502/503/504 gateway glitches cause operations to fail immediately if they encounter a single network blip.
* **Proposal:**
  * Create a robust retry decorator:
    ```python
    @retry(
        exceptions=(PlaywrightTimeoutError, NetworkError, ServerError),
        max_attempts=3,
        base_delay=1.0,
        max_delay=8.0,
        jitter=True,
    )
    def fetch_with_retry(...): ...
    ```
  * Distinguish non-retryable errors (e.g., 401 Unauthorized, 403 Forbidden, Account Locked) from retryable transport errors.
* **Impact:** Drastic reduction in job aborts caused by brief intranet flakiness.

---

### 8. Standardized Domain Exception Hierarchy
* **Target Files:** `coretax_browser.py`, `spt_desktop/diagnostics.py`, `spt_desktop/faktur.py`, `spt_desktop/auth.py`.
* **Problem:** Broad `except Exception:` blocks swallow context or surface generic messages that complicate root cause analysis.
* **Proposal:**
  * Establish a clear exception tree:
    * `SPTDownloaderError` (Base)
      * `AuthenticationError` (`InvalidCredentialsError`, `SessionExpiredError`, `MfaRequiredError`)
      * `ExtractionError` (`SchemaMismatchError`, `MissingElementError`, `CorruptPayloadError`)
      * `PublicationError` (`FileLockedError`, `DiskFullError`, `IntegrityCheckFailedError`)
  * Ensure every exception carries structured error codes and sanitised human-readable descriptions.
* **Impact:** Accurate error categorization in UI dialogues and machine-readable diagnostic logs.

---

### 9. Robust Transactional Publication on Windows File System Locks
* **Target Files:** `spt_desktop/output.py`, `spt_desktop/output_windows.py`, `coretax_exporter.py`.
* **Problem:** If a target Excel file or folder is open in Microsoft Excel or locked by an anti-virus scanner, publication can fail midway, leaving orphaned partial files.
* **Proposal:**
  * Adopt a strict two-phase commit publication pattern:
    1. Write and verify all files in a hidden staging directory (`.staging_<job_id>`).
    2. Attempt atomic replace / move of verified files into the final destination directory.
  * If a `PermissionError` (Windows error 32/13) occurs, prompt the user with a retry dialogue ("File is open in Excel: please close it and click Retry") before rolling back staging artifacts.
* **Impact:** Zero risk of corrupted or half-written final output directories.

---

## Category D: Security, Privacy & Data Integrity

### 10. Automated PII and Secret Redaction Filter in Diagnostics & Debug Logs
* **Target Files:** `spt_desktop/diagnostics.py`, `spt_desktop/diagnostic_store.py`.
* **Problem:** Diagnostic traces and crash logs might inadvertently capture sensitive Indonesian tax data (16-digit NPWP, NIK, company names, revenue numbers, passwords, auth tokens).
* **Proposal:**
  * Implement an automatic stream sanitizer in `diagnostics.record()` that matches and masks:
    * NPWP / NIK patterns: `\b\d{16}\b` $\rightarrow$ `\g<1>[:4]...[last4]`
    * Session / Bearer tokens, cookies, and HTTP Authorization headers
    * JSON fields matching `(?i)(password|secret|pin|token|authorization|raw_credentials)`
* **Impact:** Guarantees diagnostic logs can be safely shared for debugging without violating data protection standards.

---

### 11. Cryptographic Checksum Verification for Exported Artifacts
* **Target Files:** `coretax_exporter.py`, `coretax_attachments.py`, `spt_desktop/faktur_excel.py`.
* **Problem:** Downloads and exports are validated only by file existence and byte size, lacking verifiable proof against silent disk corruption or truncation.
* **Proposal:**
  * Generate a `manifest-sha256.json` alongside every export:
    ```json
    {
      "created_at": "2026-12-09T14:30:00Z",
      "files": {
        "SPT_Masa_PPN_1111.xlsx": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
        "Laporan_Keuangan_Auditan.pdf": "ca978112ca1bbdcaf0643e036658e6601b3e9b69d32d3f144d2d46e809e5ca70"
      }
    }
    ```
  * Verify hashes immediately upon write completion.
* **Impact:** Provides tamper-evident audit trails and verified data integrity for tax compliance.

---

### 12. CSV and Excel Formula Injection (CSV Injection) Sanitization Guard
* **Target Files:** `spt_desktop/faktur_excel.py`, `coretax_exporter.py`, `spt_desktop/output.py`.
* **Problem:** Taxpayer names, item descriptions, or transaction notes starting with `=`, `+`, `-`, or `@` could trigger formula execution or external link lookups when opened in Microsoft Excel.
* **Proposal:**
  * Enforce formula sanitization on all raw text strings before writing to CSV/Excel:
    ```python
    def sanitize_cell_value(val: str) -> str:
        if isinstance(val, str) and val and val[0] in ('=', '+', '-', '@', '\t', '\r'):
            return "'" + val
        return val
    ```
* **Impact:** Eliminates CSV injection / Dynamic Data Exchange (DDE) security risks when processing unverified third-party invoice descriptions.

---

## Category E: Desktop GUI (Tkinter) & User Experience

### 13. Thread-Safe UI State Machine with Async Queue Dispatching
* **Target Files:** `spt_desktop/app.py`, `spt_desktop/controller.py`, `spt_desktop/ui_state.py`.
* **Problem:** Direct manipulation of Tkinter widgets across worker thread callbacks can occasionally lead to GUI freezes or race conditions.
* **Proposal:**
  * Enforce strict unidirectional data flow: Worker $\rightarrow$ `queue.Queue` $\rightarrow$ `root.after()` polling loop $\rightarrow$ `UIStateManager` $\rightarrow$ Widget update.
  * Model all UI states (`IDLE`, `AUTHENTICATING`, `SELECTING_SCOPE`, `DOWNLOADING`, `CANCELLED`, `COMPLETED`, `ERROR`) as an explicit finite-state machine (FSM).
* **Impact:** Eliminates GUI lockups, prevents illegal state transitions (e.g. clicking download while already running), and ensures smooth 60 FPS responsiveness.

---

### 14. Granular Download Progress & Throughput Metrics
* **Target Files:** `spt_desktop/app.py`, `spt_desktop/events.py`, `spt_desktop/worker.py`.
* **Problem:** Progress is currently reported in coarse percentage leaps without item counts or transfer rates, leaving users uncertain about job status during long downloads.
* **Proposal:**
  * Provide rich real-time progress indicators:
    * Sub-task label: `"Downloading Lampiran IV (Row 450/1200)..."`
    * Transfer metrics: `"Speed: 3.2 MB/s | Est. remaining: 45s"`
    * Smooth dual progress bar: Total Job Progress vs Current Sub-task Progress.
* **Impact:** Dramatically improves user confidence during large or multi-year batch operations.

---

### 15. Per-Monitor High-DPI Scaling & Dark Mode Support for Windows 10/11
* **Target Files:** `spt_desktop/windows.py`, `spt_desktop/ui_theme.py`, `spt_desktop/app.py`.
* **Problem:** Tkinter applications can appear blurry or distorted when dragged between monitors with different scaling factors (e.g., 100% and 150% scaling).
* **Proposal:**
  * Enable Windows Per-Monitor V2 DPI awareness (`SetProcessDpiAwarenessContext(DPI_AWARENESS_CONTEXT_PER_MONITOR_AWARE_V2)`).
  * Dynamically recalculate font sizes, padding, and icon assets on `WM_DPICHANGED` messages.
  * Integrate Windows theme detection via `AppsUseLightTheme` registry key to automatically adjust theme palettes (Light / Dark).
* **Impact:** Crisp, modern, native Windows 10/11 desktop appearance.

---

## Category F: Testing, CI/CD & Developer Experience

### 16. Environment-Agnostic Headless Browser Fixture for Cross-Platform CI
* **Target Files:** `tests/conftest.py`, `tests/support_*.py`, `tests/*_fixture.py`.
* **Problem:** Test browser fixtures explicitly launch `channel='msedge'`, which causes tests to fail in standard Linux/Docker environments lacking Microsoft Edge.
* **Proposal:**
  * Centralize Playwright browser fixture initialization in `tests/conftest.py`:
    ```python
    @pytest.fixture(scope='session')
    def browser_engine(playwright):
        # Auto-detect available browser channel
        channel = 'msedge' if sys.platform == 'win32' else None
        return playwright.chromium.launch(
            channel=channel,
            headless=True,
            args=['--disable-blink-features=AutomationControlled']
        )
    ```
* **Impact:** Seamless test execution on Linux developer machines, macOS, and GitHub Actions Linux runners.

---

### 17. Dynamic CI Test Sharding & Runtime Balancing
* **Target Files:** `.github/workflows/windows-build.yml`, `scripts/ci_sharding.py`.
* **Problem:** Static grouping of test files across the four Windows CI shards leads to uneven run times (some shards finish in 4 minutes, others take 15+ minutes).
* **Proposal:**
  * Integrate timing-based dynamic sharding (e.g., using `pytest-split` or historical test duration metadata).
  * Dynamically partition test suites to ensure each shard executes in approximately equal time.
* **Impact:** Reduces overall CI pipeline turnaround time by up to 40%.

---

### 18. Coretax DOM & API Schema Drift Detection Tests
* **Target Files:** `tests/test_corporate_dom_structure.py`, `tests/support_json_corpus.py`.
* **Problem:** Portal updates from DJP can change CSS classes, component tags (e.g., PrimeNG upgrades), or JSON packet schemas without warning.
* **Proposal:**
  * Implement automated contract/drift tests that validate parser definitions against versioned schema fixtures.
  * Provide actionable alert outputs indicating exactly which selector or JSON key changed.
* **Impact:** Rapid diagnosis and patch development whenever DJP deploys upstream portal updates.

---

## Next Steps

1. Select priority items from this roadmap for milestone planning.
2. Formulate pull request batches categorized by risk level (Non-breaking architectural changes $\rightarrow$ Performance optimizations $\rightarrow$ Feature upgrades).
3. Review corresponding test coverage ratchets in `.coveragerc` and `coverage-policy.json`.
