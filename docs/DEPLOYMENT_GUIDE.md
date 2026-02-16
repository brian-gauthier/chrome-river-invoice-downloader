# Enterprise Deployment Guide

This guide covers deploying Chrome River Invoice Downloader in enterprise environments with service accounts, scheduled tasks, and centralized monitoring.

## Table of Contents

- [Deployment Architecture](#deployment-architecture)
- [Service Account Setup](#service-account-setup)
- [Installation](#installation)
- [Scheduled Task Configuration](#scheduled-task-configuration)
- [Centralized Logging](#centralized-logging)
- [Monitoring and Alerts](#monitoring-and-alerts)
- [High Availability](#high-availability)
- [Security Hardening](#security-hardening)
- [Backup and Recovery](#backup-and-recovery)

---

## Deployment Architecture

### Recommended Architecture

```
┌─────────────────────────────────────────────────────┐
│ Windows Server 2019/2022 (Dedicated VM)            │
│                                                     │
│  ┌───────────────────────────────────────────┐    │
│  │ PowerShell Scripts                        │    │
│  │  - Get-InvoicePDFs.ps1                    │    │
│  │  - Test-InvoicePDFIntegrity.ps1           │    │
│  └───────────────────────────────────────────┘    │
│           │                                         │
│           ↓                                         │
│  ┌───────────────────────────────────────────┐    │
│  │ Windows Task Scheduler                    │    │
│  │  - Daily at 6:00 AM                       │    │
│  │  - Runs as Service Account                │    │
│  └───────────────────────────────────────────┘    │
│           │                                         │
│           ↓                                         │
│  ┌───────────────────────────────────────────┐    │
│  │ Network Share (Output)                    │    │
│  │  \\fileserver\InvoiceReports              │    │
│  │  - Accessible by finance team             │    │
│  │  - Backed up nightly                      │    │
│  └───────────────────────────────────────────┘    │
│           │                                         │
│           ↓                                         │
│  ┌───────────────────────────────────────────┐    │
│  │ Monitoring & Logging                      │    │
│  │  - Event Log entries                      │    │
│  │  - SIEM integration (optional)            │    │
│  │  - Email alerts on failures               │    │
│  └───────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────┘
           │
           ↓
    ChromeRiver API
    (service.chromeriver.com)
```

### Environment Specifications

**Minimum Requirements**:
- Windows Server 2016+ or Windows 10+
- 2 CPU cores
- 4 GB RAM
- 50 GB disk (for PDF storage)
- Network access to ChromeRiver API
- PowerShell 5.1+

**Recommended Specifications**:
- Windows Server 2019/2022
- 4 CPU cores
- 8 GB RAM
- 500 GB disk (SSD preferred)
- 1 Gbps network connection
- PowerShell 7+

---

## Service Account Setup

### 1. Create Service Account

```powershell
# On domain controller or via AD Users and Computers
New-ADUser -Name "svc_chromeriver" `
    -SamAccountName "svc_chromeriver" `
    -UserPrincipalName "svc_chromeriver@company.com" `
    -Description "Chrome River Invoice Downloader Service Account" `
    -Enabled $true `
    -PasswordNeverExpires $true `
    -CannotChangePassword $true
```

### 2. Grant Permissions

**On Application Server**:
```powershell
# Add to local administrators (if needed for credential setup)
# Or grant specific folder permissions

# Grant permissions to installation folder
icacls "C:\ChromeRiverInvoices" /grant "DOMAIN\svc_chromeriver:(OI)(CI)F" /T

# Grant permissions to output folder
icacls "\\fileserver\InvoiceReports" /grant "DOMAIN\svc_chromeriver:(OI)(CI)M" /T
```

**Task Scheduler Permissions**:
```powershell
# Grant "Log on as a batch job" right
# Use Local Security Policy or Group Policy:
# Computer Configuration > Windows Settings > Security Settings > Local Policies > User Rights Assignment
# Add svc_chromeriver to "Log on as a batch job"
```

### 3. Password Management

**Option 1: Group Managed Service Account (gMSA)** _(Recommended)_

```powershell
# Create gMSA (requires Windows Server 2012+)
New-ADServiceAccount -Name "svc_chromeriver" `
    -DNSHostName "svc_chromeriver.company.com" `
    -PrincipalsAllowedToRetrieveManagedPassword "SERVER01$"

# Install on target server
Install-ADServiceAccount -Identity "svc_chromeriver"

# No password management needed - automatic rotation
```

**Option 2: Regular Service Account**

- Set complex password (25+ characters)
- Store password in enterprise vault (CyberArk, Azure Key Vault, etc.)
- Rotate password annually
- Update scheduled task when password changes

---

## Installation

### 1. Server Preparation

```powershell
# Create installation directory
New-Item -Path "C:\ChromeRiverInvoices" -ItemType Directory -Force

# Create output directory (or use network share)
New-Item -Path "\\fileserver\InvoiceReports" -ItemType Directory -Force
```

### 2. Deploy Application Files

```powershell
# Clone repository or copy files
# If using Git:
cd C:\ChromeRiverInvoices
git clone https://github.com/YOUR_ORG/chrome-river-invoice-downloader.git .

# Or copy from deployment package
# Copy-Item \\deployment-server\ChromeRiver\* C:\ChromeRiverInvoices -Recurse
```

### 3. Configure Application

**As Service Account** (important - credentials must be created by same account that runs scheduled task):

```powershell
# Switch to service account
runas /user:DOMAIN\svc_chromeriver powershell.exe

# In new PowerShell window (running as service account):
cd C:\ChromeRiverInvoices\scripts

# Create configuration
Copy-Item ..\examples\config.template.json config.json

# Edit configuration with production values
notepad config.json
```

**Production config.json**:
```json
{
  "CompanyName": "Acme Corporation",
  "ChromeRiverAPI": {
    "BaseUrl": "https://service.chromeriver.com/v1/invoice-api",
    "DaysBack": 30,
    "MaxParallelDownloads": 10
  },
  "OutputSettings": {
    "OutputFolder": "\\\\fileserver\\InvoiceReports\\ChromeRiver",
    "MasterListFile": "MasterInvoiceList.txt",
    "InvoiceListFile": "InvoiceList.json",
    "ErrorLogPrefix": "ErrorLog"
  },
  "APIParameters": {
    "GetImage": true,
    "GetPDFReport": true,
    "ImageFirst": false
  },
  "ValidationSettings": {
    "MaxRetryAttempts": 3,
    "RetryStateFile": "PDFRetryState.json",
    "ValidationReportFile": "ValidationReport.txt",
    "PermanentFailuresFile": "PermanentFailures.txt"
  }
}
```

### 4. Set Up Credentials

**Still as service account**:

```powershell
# Run credential setup
.\Setup-SecureCredentials.ps1

# Enter API credentials when prompted:
# - API Key: (from ChromeRiver admin)
# - Chain ID: (your organization's chain)
# - Customer Code: (your organization's code)
```

### 5. Test Execution

```powershell
# Test download script
.\Get-InvoicePDFs.ps1

# Verify:
# - PDFs downloaded to output folder
# - Master list created/updated
# - No errors in error log

# Test validation script
.\Test-InvoicePDFIntegrity.ps1

# Verify:
# - Validation report generated
# - No permanent failures
```

---

## Scheduled Task Configuration

### Option 1: PowerShell (Recommended)

```powershell
# Create scheduled task
$action1 = New-ScheduledTaskAction -Execute "powershell.exe" `
    -Argument "-ExecutionPolicy Bypass -NoProfile -File `"C:\ChromeRiverInvoices\scripts\Get-InvoicePDFs.ps1`""

$action2 = New-ScheduledTaskAction -Execute "powershell.exe" `
    -Argument "-ExecutionPolicy Bypass -NoProfile -File `"C:\ChromeRiverInvoices\scripts\Test-InvoicePDFIntegrity.ps1`""

$trigger = New-ScheduledTaskTrigger -Daily -At 6:00AM

$settings = New-ScheduledTaskSettingsSet `
    -ExecutionTimeLimit (New-TimeSpan -Hours 2) `
    -RestartCount 3 `
    -RestartInterval (New-TimeSpan -Minutes 5) `
    -StartWhenAvailable

$principal = New-ScheduledTaskPrincipal `
    -UserId "DOMAIN\svc_chromeriver" `
    -LogonType Password `
    -RunLevel Highest

# Register download task
Register-ScheduledTask -TaskName "ChromeRiver-InvoiceDownload" `
    -Action $action1 `
    -Trigger $trigger `
    -Settings $settings `
    -Principal $principal `
    -Description "Download invoices from ChromeRiver API"

# Register validation task (runs 15 minutes after download)
$trigger2 = New-ScheduledTaskTrigger -Daily -At 6:15AM
Register-ScheduledTask -TaskName "ChromeRiver-InvoiceValidation" `
    -Action $action2 `
    -Trigger $trigger2 `
    -Settings $settings `
    -Principal $principal `
    -Description "Validate and retry failed invoice downloads"
```

### Option 2: Task Scheduler GUI

1. Open Task Scheduler (`taskschd.msc`)
2. Create New Task
3. **General Tab**:
   - Name: `ChromeRiver-InvoiceDownload`
   - User: `DOMAIN\svc_chromeriver`
   - Run whether user is logged on or not: ✓
   - Run with highest privileges: ✓
4. **Triggers Tab**:
   - New → Daily at 6:00 AM
   - Enabled: ✓
5. **Actions Tab**:
   - Program: `powershell.exe`
   - Arguments: `-ExecutionPolicy Bypass -NoProfile -File "C:\ChromeRiverInvoices\scripts\Get-InvoicePDFs.ps1"`
   - Start in: `C:\ChromeRiverInvoices\scripts`
6. **Settings Tab**:
   - Allow task to run on demand: ✓
   - Stop task if runs longer than: 2 hours
   - If running task does not end when requested, force stop: ✓
   - If task fails, restart every: 5 minutes (3 attempts)

Repeat for validation task (at 6:15 AM).

### Task Sequencing (Advanced)

Create wrapper script for sequential execution:

**RunInvoiceWorkflow.ps1**:
```powershell
###############################
# Invoice Download Workflow
###############################
$ErrorActionPreference = "Stop"
$scriptPath = "C:\ChromeRiverInvoices\scripts"

try {
    # Step 1: Download
    Write-Host "Starting invoice download..." -ForegroundColor Cyan
    & "$scriptPath\Get-InvoicePDFs.ps1"

    if ($LASTEXITCODE -ne 0) {
        Write-Host "Download failed with exit code: $LASTEXITCODE" -ForegroundColor Red
        exit $LASTEXITCODE
    }

    # Step 2: Validate (only if download succeeded)
    Write-Host "`nStarting validation..." -ForegroundColor Cyan
    & "$scriptPath\Test-InvoicePDFIntegrity.ps1"

    if ($LASTEXITCODE -ne 0) {
        Write-Host "Validation completed with warnings (exit code: $LASTEXITCODE)" -ForegroundColor Yellow
    }

    Write-Host "`nWorkflow completed successfully!" -ForegroundColor Green
    exit 0
}
catch {
    Write-Host "ERROR: $_" -ForegroundColor Red
    exit 1
}
```

Schedule single task to run `RunInvoiceWorkflow.ps1`.

---

## Centralized Logging

### Windows Event Log Integration

Add event log entries:

```powershell
# Add to Get-InvoicePDFs.ps1 (after download completes)
$source = "ChromeRiverInvoices"
if (![System.Diagnostics.EventLog]::SourceExists($source)) {
    New-EventLog -LogName Application -Source $source
}

Write-EventLog -LogName Application -Source $source -EventId 1000 -EntryType Information `
    -Message "Downloaded $($stats.Downloaded) invoices. Failed: $($stats.Failed)"
```

### SIEM Integration

**Forward logs to Splunk/ELK**:

```powershell
# Export logs to JSON for SIEM ingestion
$logEntry = @{
    timestamp = Get-Date -Format "o"
    source = "ChromeRiverInvoices"
    host = $env:COMPUTERNAME
    downloaded = $stats.Downloaded
    failed = $stats.Failed
    duration = $elapsed.TotalSeconds
} | ConvertTo-Json

$logEntry | Out-File "\\logserver\ChromeRiver\$(Get-Date -Format 'yyyyMMdd_HHmmss').json"
```

### Centralized Error Log Storage

```json
// In config.json - use network share
"OutputSettings": {
  "OutputFolder": "\\\\fileserver\\InvoiceReports\\Logs",
  "ErrorLogPrefix": "\\\\logserver\\ChromeRiver\\ErrorLog"
}
```

---

## Monitoring and Alerts

### Performance Counters

Monitor key metrics:

```powershell
# Create custom performance counters
$category = "ChromeRiver Invoices"
if (![System.Diagnostics.PerformanceCounterCategory]::Exists($category)) {
    $counters = New-Object System.Diagnostics.CounterCreationDataCollection

    $counter1 = New-Object System.Diagnostics.CounterCreationData
    $counter1.CounterName = "Invoices Downloaded"
    $counter1.CounterType = "NumberOfItems32"
    $counters.Add($counter1)

    [System.Diagnostics.PerformanceCounterCategory]::Create(
        $category,
        "Chrome River invoice download metrics",
        [System.Diagnostics.PerformanceCounterCategoryType]::SingleInstance,
        $counters
    )
}

# Update counter after download
$pc = New-Object System.Diagnostics.PerformanceCounter($category, "Invoices Downloaded", $false)
$pc.RawValue = $stats.Downloaded
```

### Email Alerts

Add email notification for failures:

```powershell
# Add to Get-InvoicePDFs.ps1 or Test-InvoicePDFIntegrity.ps1
if ($stats.Failed -gt 0 -or $stats.PermanentFailures -gt 0) {
    $params = @{
        To = "finance-team@company.com"
        From = "chromeriver-alerts@company.com"
        Subject = "ChromeRiver Invoice Download Alert"
        Body = @"
Invoice download completed with errors:

- Downloaded: $($stats.Downloaded)
- Failed: $($stats.Failed)
- Permanent Failures: $($stats.PermanentFailures)

Error log: $errorLogFile
"@
        SmtpServer = "smtp.company.com"
    }

    Send-MailMessage @params
}
```

### Health Check Endpoint

Create health check script:

**HealthCheck.ps1**:
```powershell
$health = @{
    status = "healthy"
    lastRun = $null
    errors = 0
}

# Check last run time
$masterList = "\\fileserver\InvoiceReports\ChromeRiver\MasterInvoiceList.txt"
if (Test-Path $masterList) {
    $lastModified = (Get-Item $masterList).LastWriteTime
    $hoursSinceRun = ((Get-Date) - $lastModified).TotalHours

    if ($hoursSinceRun > 26) {  # Should run daily
        $health.status = "warning"
    }

    $health.lastRun = $lastModified
}

# Check for recent errors
$errorLog = Get-ChildItem "\\fileserver\InvoiceReports\ChromeRiver" -Filter "ErrorLog_*.txt" |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 1

if ($errorLog) {
    $health.errors = (Get-Content $errorLog.FullName).Count
}

$health | ConvertTo-Json
```

Run via monitoring system (Nagios, PRTG, etc.).

---

## High Availability

### Failover Configuration

**Primary/Secondary Server Setup**:

```
Primary Server (SERVER01)
  ↓ (runs normally)
Scheduled Task @ 6:00 AM
  ↓
If fails 3 times...
  ↓
Secondary Server (SERVER02)
Scheduled Task @ 6:30 AM (delayed)
  ↓
Checks if primary completed
  - If yes: Skip execution
  - If no: Run download
```

**Implementation**:

```powershell
# On secondary server - check if primary completed
$primaryMarker = "\\fileserver\InvoiceReports\.primary_completed_$(Get-Date -Format 'yyyyMMdd')"

if (Test-Path $primaryMarker) {
    Write-Host "Primary server already completed. Exiting." -ForegroundColor Green
    exit 0
}

# Run download
.\Get-InvoicePDFs.ps1

# Create completion marker (on primary server)
New-Item $primaryMarker -ItemType File -Force
```

### Load Balancing

For high-volume environments, split by date range:

**Server 1**: Days 1-15
**Server 2**: Days 16-31

```json
// Server 1 config
{
  "ChromeRiverAPI": {
    "DaysBack": 15
  }
}

// Server 2 config - custom date range script needed
```

---

## Security Hardening

### File System Permissions

```powershell
# Restrict access to installation folder
icacls "C:\ChromeRiverInvoices" /inheritance:r
icacls "C:\ChromeRiverInvoices" /grant "SYSTEM:(OI)(CI)F"
icacls "C:\ChromeRiverInvoices" /grant "Administrators:(OI)(CI)F"
icacls "C:\ChromeRiverInvoices" /grant "DOMAIN\svc_chromeriver:(OI)(CI)M"

# Restrict credentials folder
icacls "C:\ChromeRiverInvoices\scripts\Credentials" /inheritance:r
icacls "C:\ChromeRiverInvoices\scripts\Credentials" /grant "DOMAIN\svc_chromeriver:(OI)(CI)F"
```

### Audit Logging

```powershell
# Enable auditing on credentials folder
auditpol /set /subcategory:"File System" /success:enable /failure:enable

# Configure SACL
$acl = Get-Acl "C:\ChromeRiverInvoices\scripts\Credentials"
$auditRule = New-Object System.Security.AccessControl.FileSystemAuditRule(
    "Everyone",
    "ReadData,WriteData,Delete",
    "Success,Failure"
)
$acl.AddAuditRule($auditRule)
Set-Acl "C:\ChromeRiverInvoices\scripts\Credentials" $acl
```

### Network Security

- **Whitelist ChromeRiver IPs** in firewall (if using egress filtering)
- **Use TLS 1.2+** (already enforced in scripts)
- **Consider API Gateway** for centralized API access control

---

## Backup and Recovery

### What to Back Up

| Item | Location | Frequency | Retention |
|------|----------|-----------|-----------|
| Application files | `C:\ChromeRiverInvoices` | Weekly | 4 weeks |
| Configuration | `scripts\config.json` | Daily | 30 days |
| Credentials | `scripts\Credentials\*` | Daily | 90 days |
| Master list | Output folder | Daily | 90 days |
| PDFs | Output folder | Daily | 7 years (compliance) |
| Logs | Output folder | Daily | 90 days |

### Backup Script

```powershell
# Automated backup script
$backupRoot = "\\backupserver\ChromeRiver"
$date = Get-Date -Format "yyyyMMdd"

# Backup application
robocopy "C:\ChromeRiverInvoices" "$backupRoot\Application\$date" /MIR /R:3 /W:5

# Backup PDFs (incremental)
robocopy "\\fileserver\InvoiceReports" "$backupRoot\PDFs\$date" /E /R:3 /W:5
```

### Recovery Procedures

**Disaster Recovery**:

1. **Provision new server** (same OS version)
2. **Restore application files** from backup
3. **Restore configuration** from backup
4. **Restore credentials** from backup (must be on same machine or re-encrypt)
5. **Test execution** with small date range
6. **Resume scheduled tasks**

**Recovery Time Objective (RTO)**: < 4 hours
**Recovery Point Objective (RPO)**: < 24 hours (daily backups)

---

## Maintenance

### Regular Tasks

| Task | Frequency | Procedure |
|------|-----------|-----------|
| Review error logs | Weekly | Check for patterns or recurring issues |
| Verify PDF count | Monthly | Compare to expected invoice volume |
| Rotate API keys | Annually | Run Setup-SecureCredentials.ps1 |
| Update application | Quarterly | Pull latest from repository |
| Test disaster recovery | Annually | Full DR test on secondary server |
| Archive old PDFs | Annually | Move to cold storage (7-year retention) |

### Capacity Planning

Monitor and plan for growth:

```powershell
# Check disk usage
Get-ChildItem "\\fileserver\InvoiceReports" -Recurse |
    Measure-Object -Property Length -Sum |
    Select-Object @{N="Total GB";E={[math]::Round($_.Sum/1GB,2)}}

# Estimate annual growth
# Average: 100 invoices/day × 2 MB/invoice × 365 days = ~73 GB/year
```

---

**Last Updated**: 2026-02-16
**Version**: 1.0.0
