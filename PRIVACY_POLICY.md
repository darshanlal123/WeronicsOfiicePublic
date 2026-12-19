# Privacy Policy, System Information Notice & License Terms

**Software:** Weronics Office Suite (Desktop Installer & Portable Editions)  
**Developer / Operator:** Darshan Lal · **Weronics**  
**Effective Date:** December 19, 2026 · **Policy Version:** `1.0`

---

## 1. Purpose of This Notice (Installed & Portable Versions)

This document explains in plain terms **what information Weronics Office Suite reads from your Windows computer, why it is collected, where it is stored, and what control you have** — whether you install the Desktop Setup (`Weronics-Office-Suite-Setup-*.exe`) or run the Portable edition (`Weronics-Office-Suite-Portable-*.exe`).

- **During Desktop Setup (`NSIS`):** You are shown the License & Privacy Agreement (`LICENSE_AND_PRIVACY.txt`) and must click **I Agree** before installation proceeds.
- **On First Launch (Portable `.exe` & Installed Edition):** Before any system inventory is recorded or synced, the app displays the **Privacy Notice & System Information Disclosure** dialog requiring explicit acceptance. If you click **Decline & Exit**, the application closes without recording system inventory.

---

## 2. Exact System Information We Collect

Once accepted, the application reads the following local Windows diagnostics:

| Category | Exact Fields Read | Why It Is Needed |
| :--- | :--- | :--- |
| **Machine Identity** | `MachineId` (one-way SHA-256 hash of Windows `MachineGuid`, hostname, install mode, executable path) | Distinguish Installed vs Portable launches and prevent duplicate device entries |
| **Device & OS Info** | Computer Hostname, Windows OS Username, Windows Edition & Build, CPU Model/Cores, Total RAM (GB) | Support diagnostics, Admin system inventory, and compatibility verification |
| **Local Network Info** | Active LAN/Wi-Fi IPv4 address(es), Primary MAC Address | Multi-PC LAN/Wi-Fi pairing, SQL Server discovery, and ping/latency diagnostics |
| **Application Info** | Install Mode (`Installed (Setup)` / `Portable (.exe)`), App Version, Executable File Path, Launch Count, First/Last Seen Timestamp, Connected SQL Server Target | Track rollout versions (`Setup` vs `Portable`) and assist troubleshooting |

### What We NEVER Collect or Upload to Weronics Cloud
- We **never** send your SQL Server database rows, patient/school/pharmacy/bloodbank records, Crystal Report contents, or SQL/Admin/GitHub credentials to Weronics or any third-party cloud server.
- The software contains **no advertising trackers or third-party analytics SDKs**.

---

## 3. Where Data Is Stored & Network Connections Made

1. **Local App Storage (`%AppData%\weronics-office-suite\`):**
   - Stores your SQL connection profiles (passwords encrypted locally via Windows DPAPI `safeStorage`), backup folder preferences, privacy consent timestamp, and local launch history (`weronics-systems-history.json`).
2. **Optional Private `OfficeCRM` Database:**
   - Only if you or your organization connect a primary **`OfficeCRM`** SQL Server database, non-secret installation records (`AdminInstalledSystems`), update history, and audit events (`AdminSecurityEvents`) are synced into your own private SQL Server under your control.
3. **GitHub Update Check (`darshanlal123/WeronicsOfiicePublic`):**
   - When checking for updates or downloading updates, the app connects over HTTPS to GitHub Releases solely to check version numbers and download `.exe` release packages. No machine inventory or SQL data is transmitted to GitHub.
4. **Optional LAN Pairing Beacon (`Port 45890`):**
   - Only active when manually started by the user in **Network → 1. Server Setup**. Broadcasts only non-secret local network configuration (Hostname, IPv4, SQL TCP ports, Shared Folder UNC names, Regional Date format) on your local network so your Client PCs can configure themselves automatically.

---

## 4. User Responsibility, System Changes & Warranty Disclaimer

- Features that modify SQL databases (`Restore`, `Shrink`, `Detach`, `Drop`, `Company Database` updates), Crystal Report files (`Set Location`), or Windows configuration (`Firewall`, `Private` network profile, `AllowInsecureGuestAuth`, `hosts`, `en-US` `dd-MMM-yyyy` date format, `Shares`) operate **only when explicitly triggered by the user** (and approved via Windows UAC where Administrator rights are needed).
- Always create and verify database backups before running database or report batch operations.
- **No Warranty:** Provided **"AS IS"** without express or implied warranties. Neither Darshan Lal nor Weronics is liable for accidental data loss, network downtime, or misconfiguration resulting from user-initiated operations.

---

## 5. Inspecting or Clearing Your Local Data

- You can review this Privacy Policy & your acceptance record anytime inside the app via **About (`Weronics by Darshan Lal`) → Privacy & Terms** or the footer **`Privacy & Terms`** link.
- Admin users can open the local data folder or remove system records cleanly via **Admin Panel → Installed Systems**.
- Uninstalling the app or deleting `%AppData%\weronics-office-suite\` removes all locally stored history and consent files.
