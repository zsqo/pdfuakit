# PDFUAKit — 100% Offline AI Layout & ISO 14289-1 (PDF/UA-1) Accessibility Workstation

**PDFUAKit** is a zero-upload Windows 10/11 desktop workbench (`PdfUaKit.Workbench.exe`), command-line engine (`pdfuakit.exe`), and local `stdio` Model Context Protocol server (`pdfuakit-mcp.exe`) engineered for **U.S. DOJ ADA Title II (April 26, 2027)** and **European Accessibility Act (EAA / EN 301 549)** PDF compliance.

Every byte of document layout analysis, content-stream surgery, and Matterhorn Protocol 89-condition auditing runs **100% locally on your Windows machine**—making it safe for FERPA university coursework, municipal financial schedules, HIPAA clinical forms, and restricted procurement records.

- **Zero-Upload Browser PDF/UA-1 Inspector & Docs**: [https://pdfuakit.pages.dev](https://pdfuakit.pages.dev/?ref=github_readme)
- **Editions & Offline ECDSA P-256 License Keys**: **Free Forever** 89-condition Matterhorn CLI/GUI auditor + 3 free full remediation exports (`<= 3` pages each); [Solo Pro (\$149 perpetual) & Institutional Pack (\$399/yr, 3 seats + 7x24 Hot Folders)](https://pdfuakit.pages.dev/#pricing?ref=github_readme)

---

## Key Capabilities

- **Clean-Room `ISO 14289-1 (PDF/UA-1)` COS Binary Surgeon**: Injects `/MCID` `BDC/EMC` marked-content streams, isolates running headers/footers and decorative rules as `/Artifact`, synthesizes normalized `/StructTreeRoot` tag hierarchies (`H1`–`H6`, `P`, `L`/`LI`/`Lbl`/`LBody`, `Table`/`TH`/`TD` with `/Scope`, `Figure` with `/Alt` + `/BBox`, `Link`/`Form` `OBJR`), builds bidirectional `/ParentTree` number trees, and synchronizes `/Lang`, `/DisplayDocTitle`, `/Tabs /S`, and XMP `pdfuaid:part=1` metadata.
- **Bundled Apache-2.0 `PP-DocLayout-S` ONNX Visual AI**: Multi-column XY-Cut reading-order reconstruction, rotation-aware (`/Rotate 90/180/270`) coordinate normalization, and tiered offline AI `Alt-Text` synthesis (with optional loopback `127.0.0.1:11434` Ollama VLM integration).
- **89-Condition Matterhorn Protocol Auditor & SHA-256 Certificate**: Audits all 31 Matterhorn checkpoints (89 machine-verifiable conditions) locally—**Free Forever**—and issues a standalone, self-compliant `*.ua-certificate.pdf` attestation report verified with **0 errors** in external `veraPDF --flavour ua1`.
- **Three-Column Visual WPF Workbench (`PdfUaKit.Workbench.exe`)**: Bilingual (English / 简体中文) Windows desktop studio with drag-and-drop batch queue, `50%–300%` PDFium zoom, numbered reading-order overlays, 1-click Re-Tag / Order / Merge / Mark-Artifact, `Ctrl+Z` / `Ctrl+Y` Undo-Redo, and live Matterhorn checklist.

---

## Download & Installation (Windows 10 / 11 x64 — Self-Contained, Zero Runtime Download Needed)

### Option 1: Enterprise Windows MSI Installer (Recommended — GPO / Silent Deploy Ready)

Download **[`PdfUaKit-Setup-win-x64.msi`](https://github.com/zsqo/pdfuakit/releases/latest/download/PdfUaKit-Setup-win-x64.msi)** from the [latest GitHub Release](https://github.com/zsqo/pdfuakit/releases/latest) (adds `pdfuakit` and `pdfuakit-mcp` to `PATH` and creates the **PDFUAKit Workbench** Start Menu shortcut).

```powershell
# Silent enterprise deployment via Intune / SCCM / GPO:
msiexec /i PdfUaKit-Setup-win-x64.msi /qn /norestart
```

### Option 2: Scoop Package Manager

```powershell
scoop bucket add pdfuakit https://github.com/zsqo/pdfuakit
scoop install pdfuakit/pdfuakit
```

### Option 3: Portable ZIP Bundle (No Admin Rights Required)

Download **[`PdfUaKit-Setup-win-x64.zip`](https://github.com/zsqo/pdfuakit/releases/latest/download/PdfUaKit-Setup-win-x64.zip)**, extract anywhere, and run `PdfUaKit.Workbench.exe` or `pdfuakit.exe`.

Verify SHA-256 checksums against [`SHA256SUMS.txt`](./SHA256SUMS.txt):

```powershell
Get-FileHash .\PdfUaKit-Setup-win-x64.msi -Algorithm SHA256
```

---

## Command-Line Workstation (`pdfuakit.exe`)

```powershell
# 1. Free 89-condition Matterhorn & ISO 14289-1 audit (returns exit code 1 on non-compliance for CI/CD gates)
pdfuakit audit .\course-syllabus.pdf --format markdown

# 2. Offline ONNX layout AI + PDF/UA-1 remediation + self-compliant SHA-256 *.ua-certificate.pdf
pdfuakit remediate -i .\course-syllabus.pdf -o .\course-syllabus.ua1.pdf --lang en-US --certify

# 3. Bulk folder archive remediation with JSON compliance ledger
pdfuakit batch -i C:\Archive\Untagged -o C:\Archive\Compliant --certify --report C:\Archive\ledger.json

# 4. 7x24 Unattended Institutional Hot-Folder watch service
pdfuakit hotfolder add CampusLMS C:\Intake\In C:\Intake\Out --org "University Accessibility Office"
pdfuakit hotfolder watch --interval-sec 5
```

---

## Local `stdio` MCP Server (`pdfuakit-mcp.exe`)

Connect Claude Desktop, Cursor, Windsurf, or any MCP host to audit and remediate local PDFs with zero cloud uploads (`mcp-registry/claude_desktop_config.example.json`):

```json
{
  "mcpServers": {
    "pdfuakit": {
      "command": "C:\\Program Files\\PDFUAKit\\pdfuakit-mcp.exe",
      "args": []
    }
  }
}
```

Exposed MCP tools: `audit_pdf_ua`, `remediate_pdf_ua`, `certify_pdf_ua`, `manage_hot_folders`, `get_workstation_status`.

---

## Specimen Verification (`samples/`)

The [`samples/`](./samples/) folder includes a hostile dual-column university syllabus (`university-syllabus-untagged-before.pdf`) and its remediated output (`university-syllabus-pdfua1-after.pdf`), independently verifiable with official `veraPDF`:

```powershell
verapdf --flavour ua1 .\samples\university-syllabus-pdfua1-after.pdf
# Result: isCompliant="true", failedRules="0", failedChecks="0"
```
