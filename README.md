# Chrome River Invoice Downloader

> Automated PDF invoice download and validation system for ChromeRiver's REST API (v1)

[![PowerShell Version](https://img.shields.io/badge/PowerShell-5.1%2B-blue.svg)](https://github.com/PowerShell/PowerShell)
[![Platform](https://img.shields.io/badge/platform-Windows-lightgrey.svg)](https://www.microsoft.com/windows)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## Overview

A production-ready PowerShell solution for downloading and validating invoice PDFs from ChromeRiver's REST API. Features parallel processing, automatic retry logic, PDF integrity validation, and comprehensive error handling.

**Built for reliability**: Battle-tested architecture with thread-safe operations, persistent state management, and graceful error recovery.

## Features

### Core Functionality
- ✅ **Parallel Downloads** - Concurrent PDF downloads using PowerShell runspaces (configurable 5-10 threads)
- ✅ **Automatic Deduplication** - O(1) in-memory HashSet lookup prevents duplicate downloads
- ✅ **PDF Validation** - Multi-level integrity checks (header, EOF marker, structure)
- ✅ **Automatic Retry** - Failed downloads automatically retried up to 3 times
- ✅ **Persistent State** - Retry attempts tracked across script executions
- ✅ **Secure Credentials** - Windows DPAPI encryption (user + machine specific)
- ✅ **Thread-Safe Operations** - Mutex-protected file writes for parallel execution
- ✅ **Comprehensive Logging** - Detailed error logs and validation reports

### API Integration
- **REST API Support** - Full support for ChromeRiver Invoice API v1
- **JSON Response Handling** - Native parsing of modern REST API responses
- **ISO 8601 Date Formatting** - UTC timezone support for accurate date ranges
- **Configurable Lookback** - Adjustable date range (default: 30 days)

## Prerequisites

- **PowerShell 5.1+** (Windows PowerShell or PowerShell 7+)
- **Windows OS** (for DPAPI credential encryption)
- **ChromeRiver API Access**:
  - API Key
  - Chain ID
  - Customer Code
- **Network Access** to `service.chromeriver.com`

## Installation

### 1. Clone the Repository

```powershell
git clone https://github.com/YOUR_USERNAME/chrome-river-invoice-downloader.git
cd chrome-river-invoice-downloader
```

### 2. Configure Settings

```powershell
# Copy the configuration template
cd scripts
Copy-Item ..\examples\config.template.json config.json

# Edit config.json with your preferred editor
notepad config.json
```

**Key Configuration Settings**:

```json
{
  "ChromeRiverAPI": {
    "BaseUrl": "https://service.chromeriver.com/v1/invoice-api",
    "DaysBack": 30,                    // Days to look back for invoices
    "MaxParallelDownloads": 5          // Concurrent download threads (5-10 recommended)
  },
  "OutputSettings": {
    "OutputFolder": "C:\\InvoiceReports\\ChromeRiver",  // Your output path
    "MasterListFile": "MasterInvoiceList.txt",
    "InvoiceListFile": "InvoiceList.json",
    "ErrorLogPrefix": "ErrorLog"
  },
  "ValidationSettings": {
    "MaxRetryAttempts": 3              // Maximum retry attempts for corrupt PDFs
  }
}
```

### 3. Set Up Credentials

```powershell
# Run the credential setup utility
.\Setup-SecureCredentials.ps1
```

You'll be prompted to enter:
- **API Key** (secure input - not echoed to screen)
- **Chain ID** (e.g., "LawFirm")
- **Customer Code** (e.g., "ABC123")

Credentials are encrypted using Windows DPAPI and can only be decrypted by the same user on the same machine.

## Usage

### Download Invoices

```powershell
# Download invoices from the last 30 days (configurable)
cd scripts
.\Get-InvoicePDFs.ps1
```

**Sample Output**:
```
========================================
Chrome River Invoice Retrieval - PS5 OPTIMIZED
PowerShell Version: 5.1.19041.5247
========================================

Loading configuration...
[OK] Configuration loaded for: LawFirm Group
Loading secure credentials...
[OK] Credentials loaded successfully

Date Range: 2026-01-17T00:00:00Z to 2026-02-16T00:00:00Z (Last 30 days)
Found 47 invoice(s) in the date range

Downloading 12 invoice(s) using Runspaces (max 5 concurrent)...

[1/12] ✓ SUCCESS - 050022767897
[2/12] ✓ SUCCESS - 050022768077
...

========================================
SUMMARY REPORT
========================================
Total Invoices Found:     47
Already Exists (File):    35
Successfully Downloaded:  12
Failed:                   0
Execution Time:           00:23
========================================
```

### Validate and Retry Failed Downloads

```powershell
# Validate all downloaded PDFs and retry corrupt ones
.\Test-InvoicePDFIntegrity.ps1
```

**What it does**:
1. **Validates** all PDFs in output folder (header, EOF, structure checks)
2. **Identifies** corrupt or incomplete files
3. **Automatically retries** failed downloads (up to 3 attempts)
4. **Re-validates** retried downloads
5. **Generates reports** (validation summary, permanent failures)

**Sample Output**:
```
==> PHASE 1: PDF Validation

Scanning for PDF files in: C:\InvoiceReports\ChromeRiver
Found 47 PDF files. Validating...

Valid PDFs: 46
Corrupt PDFs: 1

==> PHASE 2: Retry Preparation
Prepared 1 PDFs for retry
Removing corrupt PDFs from master list...

==> PHASE 3: Retry Download
[1/1] ✓ RETRY SUCCESS - 050022768080

==> PHASE 4: Re-Validation & State Update
✓ 050022768080 - Downloaded and validated successfully

========================================
  VALIDATION & RETRY SUMMARY
========================================
Total PDFs Scanned:       47
Valid PDFs:               47
Corrupt PDFs Found:       1
Retry Attempts:           1
Retry Successes:          1
Permanent Failures:       0
========================================
```

## Architecture

### Script Overview

| Script | Purpose | Lines |
|--------|---------|-------|
| **Get-InvoicePDFs.ps1** | Main download script with parallel processing | ~450 |
| **Test-InvoicePDFIntegrity.ps1** | PDF validation and automatic retry | ~1000 |
| **Get-Configuration.ps1** | Configuration loader (reusable helper) | ~60 |
| **Get-SecureCredentials.ps1** | Credential loader (reusable helper) | ~50 |
| **Setup-SecureCredentials.ps1** | Credential setup utility | ~75 |

### Data Flow

```
┌─────────────────────────────────────┐
│ 1. GET INVOICE LIST (API)           │
│    PUT /v1/invoice-api/invoices     │
│    Body: { fromDate, toDate }       │
│    Response: JSON array             │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│ 2. PARSE & DEDUPLICATE              │
│    - Parse JSON response            │
│    - Load master list (HashSet)     │
│    - Filter existing files          │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│ 3. PARALLEL DOWNLOAD                │
│    - Runspace pool (5-10 threads)   │
│    - GET /invoices/images/pdf       │
│    - Thread-safe error logging      │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│ 4. UPDATE TRACKING                  │
│    - Batch append to master list    │
│    - Display summary report         │
└─────────────────────────────────────┘
```

### PDF Validation Workflow

```
Phase 1: VALIDATION
  ├─ Scan all *.pdf files in output folder
  ├─ Validate: header (%PDF-), EOF (%%EOF), structure (xref)
  └─ Identify corrupt files

Phase 2: RETRY PREPARATION
  ├─ Load retry state (PDFRetryState.json)
  ├─ Check retry count (max 3 attempts)
  ├─ Delete corrupt PDFs
  └─ Remove from master list

Phase 3: RETRY DOWNLOAD
  ├─ Re-download corrupt PDFs (parallel)
  └─ Use same API endpoint as main script

Phase 4: RE-VALIDATION
  ├─ Validate retried downloads
  ├─ Update retry state
  └─ Mark as recovered or failed_permanent

Phase 5: REPORTING
  ├─ Generate ValidationReport.txt
  ├─ Generate PermanentFailures.txt (if any)
  └─ Display summary statistics
```

## Configuration Reference

### ChromeRiver API Settings

| Setting | Description | Default | Notes |
|---------|-------------|---------|-------|
| `BaseUrl` | API base URL | `https://service.chromeriver.com/v1/invoice-api` | Do not change unless API version changes |
| `DaysBack` | Lookback period in days | `30` | Recommended: 30-90 days |
| `MaxParallelDownloads` | Concurrent threads | `5` | Range: 5-10 (test for optimal performance) |

### Output Settings

| Setting | Description | Example |
|---------|-------------|---------|
| `OutputFolder` | PDF storage location | `C:\\InvoiceReports\\ChromeRiver` |
| `MasterListFile` | Tracking file (deduplication) | `MasterInvoiceList.txt` |
| `InvoiceListFile` | API response cache | `InvoiceList.json` |
| `ErrorLogPrefix` | Error log filename prefix | `ErrorLog` |

### API Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `GetImage` | Include invoice image in PDF | `true` |
| `GetPDFReport` | Include PDF report | `true` |
| `ImageFirst` | Order: image before report | `false` |

### Validation Settings

| Setting | Description | Default |
|---------|-------------|---------|
| `MaxRetryAttempts` | Maximum retry attempts | `3` |
| `RetryStateFile` | Persistent retry state | `PDFRetryState.json` |
| `ValidationReportFile` | Validation report filename | `ValidationReport.txt` |
| `PermanentFailuresFile` | Permanent failure report | `PermanentFailures.txt` |

## API Documentation

**ChromeRiver Invoice API Swagger Documentation**:
- [Invoice API v1 - Swagger UI](https://petstore.swagger.io/?url=https://service.chromeriver.com/invoice-api-docs#/invoice-api-external-controller/getInvoicesUsingPUT)

### Key API Endpoints

#### Get Invoice List
```http
PUT /v1/invoice-api/invoices
Content-Type: application/json
Headers:
  - x-api-key: {apiKey}
  - chain-id: {chainId}
  - customer-code: {customerCode}

Body:
{
  "fromDate": "2026-01-01T00:01:00Z",
  "toDate": "2026-02-16T00:00:00Z"
}

Response: JSON array of invoice objects
[
  {
    "invoiceId": "050022767897",
    "invoiceNumber": "00120507-0126",
    "invoiceDate": "2026-01-05T16:57:34.000+0000",
    "vendorUniqueId": "2975",
    "addressUniqueId": "4297"
  }
]
```

#### Download Invoice PDF
```http
GET /v1/invoice-api/invoices/images/pdf?invoiceId={id}&getImage=true&getPDFReport=true&imageFirst=false
Headers:
  - x-api-key: {apiKey}
  - chain-id: {chainId}
  - customer-code: {customerCode}

Response: PDF binary data
```

## File Structure

```
chrome-river-invoice-downloader/
├── .github/
│   └── workflows/              # CI/CD (future)
├── docs/
│   ├── DEPLOYMENT_GUIDE.md     # Enterprise deployment
│   └── TROUBLESHOOTING.md      # Common issues
├── examples/
│   └── config.template.json    # Configuration template
├── scripts/
│   ├── Get-InvoicePDFs.ps1              # Main download script
│   ├── Test-InvoicePDFIntegrity.ps1     # Validation script
│   ├── Get-Configuration.ps1            # Config loader
│   ├── Get-SecureCredentials.ps1        # Credential loader
│   └── Setup-SecureCredentials.ps1      # Credential setup
├── .gitignore
├── LICENSE
└── README.md
```

## Security

### Credential Storage

Credentials are encrypted using **Windows DPAPI** (Data Protection API):

- ✅ **User-specific** - Can only be decrypted by the user who encrypted them
- ✅ **Machine-specific** - Can only be decrypted on the same machine
- ✅ **No plaintext** - API keys never stored in plaintext
- ✅ **Secure setup** - Input masked during credential setup
- ✅ **Not committed** - `.gitignore` excludes all credential files

### Best Practices

1. **Never commit `config.json`** - Contains company-specific paths
2. **Never commit `Credentials/` folder** - Contains encrypted credentials
3. **Use service accounts** for scheduled execution
4. **Restrict output folder permissions** to authorized users only
5. **Rotate API keys periodically** (re-run `Setup-SecureCredentials.ps1`)

## Performance

### Benchmarks

| Dataset Size | Max Parallel | Expected Duration | Memory Usage |
|--------------|-------------|-------------------|--------------|
| 10 invoices | 5 | < 30 seconds | < 100 MB |
| 50 invoices | 5 | 2-3 minutes | < 150 MB |
| 100 invoices | 5 | 4-5 minutes | < 200 MB |
| 500 invoices | 10 | 20-25 minutes | < 300 MB |

**Validation Performance**:
- 100 PDFs: < 1 second (validation only)
- 500 PDFs: < 5 seconds

### Optimization Tips

1. **Adjust `MaxParallelDownloads`**:
   - Start with 5 threads
   - Increase to 10 for faster downloads (test for stability)
   - Reduce to 3 if encountering rate limiting

2. **Reduce `DaysBack`** for incremental runs:
   - Daily runs: `DaysBack: 2` (safety buffer)
   - Weekly runs: `DaysBack: 10`

3. **Use SSD storage** for output folder (faster I/O)

## Troubleshooting

### Common Issues

#### Error: "401 Unauthorized"
**Cause**: Invalid or expired API credentials

**Solution**:
```powershell
# Re-run credential setup
.\Setup-SecureCredentials.ps1

# Verify credentials are correct (check with ChromeRiver support)
```

#### Error: "Failed to create output folder"
**Cause**: Invalid path or insufficient permissions

**Solution**:
```powershell
# Ensure parent directory exists
# Verify user has write permissions
# Use UNC paths for network drives: \\\\server\\share\\folder
```

#### Issue: Script runs but no PDFs download
**Cause**: All invoices already downloaded (deduplication working correctly)

**Solution**:
```powershell
# Check existing files in output folder
# Verify date range in config (DaysBack)
# Check MasterInvoiceList.txt for processed IDs
```

#### Issue: Corrupt PDFs detected
**Cause**: Network interruption, API issues, or incomplete transfers

**Solution**:
```powershell
# Run validation script - it will automatically retry
.\Test-InvoicePDFIntegrity.ps1

# Corrupt PDFs are retried up to 3 times
# Check PermanentFailures.txt if retries fail
```

### Debug Mode

```powershell
# Enable verbose output
$VerbosePreference = "Continue"
.\Get-InvoicePDFs.ps1

# Check error logs
Get-Content "C:\InvoiceReports\ChromeRiver\ErrorLog_*.txt"

# Check validation report
Get-Content "C:\InvoiceReports\ChromeRiver\ValidationReport.txt"
```

## Scheduled Execution

### Windows Task Scheduler

**Option 1: Daily Download + Validation**

```powershell
# Task 1: Download (runs at 6:00 AM)
Program: powershell.exe
Arguments: -ExecutionPolicy Bypass -File "C:\Path\To\scripts\Get-InvoicePDFs.ps1"

# Task 2: Validation (runs at 6:15 AM)
Program: powershell.exe
Arguments: -ExecutionPolicy Bypass -File "C:\Path\To\scripts\Test-InvoicePDFIntegrity.ps1"
```

**Option 2: Combined Script**

Create `RunBoth.ps1`:
```powershell
.\scripts\Get-InvoicePDFs.ps1
.\scripts\Test-InvoicePDFIntegrity.ps1
```

Schedule to run daily at 6:00 AM.

### Development Setup

```powershell
# Clone the repository
git clone https://github.com/YOUR_USERNAME/chrome-river-invoice-downloader.git
cd chrome-river-invoice-downloader

# Create a feature branch
git checkout -b feature/your-feature-name

# Make changes and test thoroughly
# ...

# Commit with descriptive messages
git commit -m "Add feature: description"

# Push and create pull request
git push origin feature/your-feature-name
```

## Related Projects

- **Chrome River Expense Downloader** - Sister project for expense report PDFs (same architecture)

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for version history and release notes.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Built using proven patterns from Chrome River Expense Image Downloader
- Architecture inspired by enterprise PowerShell best practices
- PDF validation approach adapted from industry-standard integrity checks

---

