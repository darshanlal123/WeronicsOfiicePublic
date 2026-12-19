# Weronics Office Suite — Complete User Guide

Welcome to **Weronics Office Suite** (engineered by **Darshan Lal · Weronics**).  
This guide explains how to install, connect, and use every tool inside the application without needing advanced SQL or networking experience.

---

## Table of Contents

1. [Download & Choose Your Edition](#1-download--choose-your-edition)
2. [First Launch & Workspace Layout](#2-first-launch--workspace-layout)
3. [SQL Server Management](#3-sql-server-management)
4. [Company Database & Verified Client Backup](#4-company-database--verified-client-backup)
5. [Report Verify (Crystal Reports 8.5)](#5-report-verify-crystal-reports-85)
6. [Network Automation (Server → Client Pairing)](#6-network-automation-server--client-pairing)
7. [Software Updates, User Login & Admin Panel](#7-software-updates-user-login--admin-panel)
8. [Troubleshooting Checklist](#8-troubleshooting-checklist)

---

## 1. Download & Choose Your Edition

Download from: **`https://github.com/darshanlal123/WeronicsOfiicePublic/releases/latest`**

- **Desktop Installer (`Weronics-Office-Suite-Setup-<version>.exe`)**
  - Direct v1.0.0 link: [`Weronics-Office-Suite-Setup-1.0.0.exe`](https://github.com/darshanlal123/WeronicsOfiicePublic/releases/download/v1.0.0/Weronics-Office-Suite-Setup-1.0.0.exe)
  - Installs cleanly for your Windows user with Start Menu and Desktop shortcuts.
  - Checks GitHub automatically and downloads updates silently in the background.
- **Portable Edition (`Weronics-Office-Suite-Portable-<version>.exe`)**
  - Direct v1.0.0 link: [`Weronics-Office-Suite-Portable-1.0.0.exe`](https://github.com/darshanlal123/WeronicsOfiicePublic/releases/download/v1.0.0/Weronics-Office-Suite-Portable-1.0.0.exe)
  - Single standalone `.exe` — double-click to run from a USB drive or desktop without installing.
  - Checks GitHub on launch and gives a **1-Click Download & Launch New Version** prompt when updates are published.

> **No Database Required to Start:** All tools (**SQL Server**, **Company Database**, **Report Verify**, **Network**) work without connecting an `OfficeCRM` database. Connecting `OfficeCRM` simply enables optional caching & admin sync.

---

## 2. First Launch & Workspace Layout

- **Sidebar:** Switch between `SQL Server`, `Report Verify`, `Company Database`, and `Network` (visible after signing in via `User Login` or unlocking `Admin Panel`). Press **`Ctrl + B`** anytime to hide/show the sidebar.
- **Topbar:**
  - **`Activity`** pill opens live background task progress and detailed diagnostics logs.
  - **Connection Pill** shows whether you are connected to `LOCAL` or `NETWORK` SQL Server, server name, and SQL version.
  - **`Light / Dark`** button (or **`Ctrl + Shift + L`**) toggles Light and Dark themes.
  - **`Updates`** button checks GitHub Releases immediately.

---

## 3. SQL Server Management

### A. Connecting to Local or LAN/Wi-Fi SQL Servers (`Connections & Auth`)
1. Pick an instance from **Quick Pick Server (This PC & LAN / Wi-Fi)** or click **`Scan LAN / Wi-Fi Servers`**.
2. To connect to a specific port on a server (e.g., multiple SQL versions on one PC), choose the instance or enter **`SQL TCP Port`** / `HOSTNAME,PORT` (such as `KVS1,1433` or `KVS1,1434`).
3. Choose **Windows Authentication** or **SQL Server Authentication** (blank SQL passwords are supported cleanly).
4. Click **`Test Connection`** to verify, then **`Connect & Save Profile`**.
   - If you have **`OfficeCRM`**, click **`Set Primary CRM`** on your main server/database to cache LAN servers and tool settings automatically.

### B. Managing Databases (`Databases & Schema`)
- **Create DB:** Enter a name and optionally pick a custom folder for `.mdf` and `.ldf` files via **Browse**.
- **Attach `.mdf` / Restore `.bak`:** Select `.bak` or `.mdf` files cleanly (with logical-to-physical `.mdf`/`.ldf` relocation support and Server Folder Browser when on a LAN Server).
- **Schema Explorer:** Click any database to search tables/views/procedures, inspect columns/types/keys, and run quick `SELECT TOP 100`.
- **Bulk Actions:** Tick multiple databases to Backup, Shrink, Detach, or Delete safely.

### C. Advanced Query Console (`SQL Query Console`)
- Open multiple query tabs, pick target database, format SQL, use built-in DBA snippets (`Server Info`, `Database Sizes`, `Active Sessions`, `Tables & Rows`, `DB Files`, `Recent Backups`, `Blocked Processes`), bookmark queries, or export results.
- Press **`F5`** or click **`Run (F5)`**; use **`Dry-Run (Rollback)`** to test modifications inside a rolled-back transaction before running for real.

### D. Verified Backups (`Backups & Health`)
1. Select **This PC Only**, **Server PC Only**, or **Both (Server + This PC)** when connected over LAN/Wi-Fi.
2. Browse the exact backup folder on Client PC and/or Server PC.
3. Keep **`CHECKPOINT`**, **`WITH CHECKSUM`**, and **`HEADERONLY + VERIFYONLY + FILELISTONLY`** enabled.
4. Click **`Backup & Verify`** — the report confirms every checkpoint passed and checks the `.bak` file on disk so you know it is restore-ready.

---

## 4. Company Database & Verified Client Backup

Manage master company registries across four software suites without opening SQL Server Management Studio:

| Module | Default Master DB | Tables Managed | Linked DB Columns |
| :--- | :--- | :--- | :--- |
| **Hospital** | `Hospital` | `dbo.Company` | `DbName` |
| **Pharmacy** | `CompanyGST` | `dbo.Company` | `Dbname` |
| **Bloodbank** | `Bloodbank` | `dbo.Company` | `Dbname`, `Imagedb`, `Logdb` |
| **School** | `SchoolComp` | `dbo.TblCompany` + `dbo.TblFinYear` | `DbName` |

### Daily Workflows
- **Quick Server/Port Switch:** Use the header **`Switch SQL Server / Instance...`** dropdown or **`Network / Port Setup`**. The top badge explicitly displays `SQL Name (Target,Port) · Version` so you always know which server instance (`1433`, `1434`, etc.) is active.
- **Database Status Badges:** Each row checks SQL Server live and displays **`Online`** (green), **`Missing`** (warning), or inactive states like **`OFFLINE` / `RESTORING`**.
- **Inline DB Re-Linking:** Pick a different database directly in the table row dropdown and click **`Save DB`** (or **`Save DBs`** for Bloodbank's 3 databases).
- **Add / Edit / Clone (`+ Year`):**
  - Click **`+ Add New Company`** / **`+ Add New School`** for a clean form pre-filled with smart defaults (`PRMODE=2`, `LAST=1`, `ST=0` for Bloodbank; `TblCompany` structural defaults & optional initial `TblFinYear` creation for School).
  - Click **`+ Year`** (Hospital) to add the next financial year under the same `CODE`, or **`Clone`** (Pharmacy/Bloodbank/School) to duplicate settings into the next `CODE`.
- **School Financial Years (`TblFinYear`):** Switch to **`2. Financial Years (TblFinYear)`** (or click **`Years (N)`** on a school row) to add/edit years (`Year1` auto-fills `Year2`, `Yr1`, `Yr2`, `FinYear`, `StDate`, `EnDate`) and toggle **`Active (1)` / `Inactive (0)`** in one click.
- **1-Click Master + Client DB Health & Verified Backup:**
  1. Click **`Backup`** on any company row.
  2. Review live **Size**, **Recovery Model**, **Active Connections**, and **Last Full Backup** for the **Master DB** and all attached **Client Data DB(s)** (`DbName`, plus `Imagedb`/`Logdb` for Bloodbank).
  3. Check/uncheck whichever databases you want to include.
  4. Pick **This PC Only**, **Server PC Only**, or **Both**, choose folders, and click **`Backup & Verify`**.

---

## 5. Report Verify (Crystal Reports 8.5)

Automate **Set Location** across an entire software's `.rpt` folder for Hospital, School, Pharmacy, or Bloodbank clients:

1. Open **Report Verify**.
2. Browse and select the **Reports Folder** containing `.rpt` files.
3. Enter your SQL Server / Instance name, login credentials, target database, and **ODBC DSN name**.
4. Run batch verification:
   - Fetches main report tables AND all subreport tables automatically.
   - Updates connection / Set Location across every `.rpt` in one pass.
   - Clearly highlights which reports succeeded vs which failed (and exact reason).
   - Click **`Open`** on any item to launch that `.rpt` directly in Crystal Reports 8.5.

---

## 6. Network Automation (Server → Client Pairing)

> **Access Control:** Sign in via **`User Login`** or unlock **`Admin Panel`** in the sidebar to access **Network**.

Designed so **anyone can connect a Server PC and Client PCs over LAN or Wi-Fi without networking knowledge**:

### Step A: On the Server PC (`1. Server Setup`)
1. Open **Network → `1. Server Setup`**.
2. Leave the recommended options checked (Firewall OFF or SQL/SMB Allow Rules, Private network profile, Discovery & Sharing services, Offline Guest sharing compatibility, SQL TCP/IP + SQLBrowser, **English (US) `dd-MMM-yyyy` date format**, and optional Shared Folder).
3. Keep **`Start Server Pairing Beacon after Apply`** checked and click **`Apply Selected Server Options`** (or click **`Start Pairing Beacon`** on the right card).
4. Keep the window open — the Server PC now broadcasts its safe network blueprint (`Hostname`, `IPv4`, `SQL Ports`, `Shared Folders`, `Date Format`) on port `45890`.

### Step B: On Each Client PC (`2. Client Setup`)
1. Open **Network → `2. Client Setup`**.
2. Click **`1. Auto-Detect Server & Check This PC`**.
3. The Client PC finds the Server PC automatically, fetches its IP/SQL ports/shares, runs **8 automatic checks**, and **auto-ticks only the settings marked `Needs Fix`** (such as Firewall, `Public` → `Private` network, Guest SMB access, `hosts` IP pinning, and `dd-MMM-yyyy` date format).
4. Click **`2. Fix Needed Issue(s) Automatically`** — the Client PC applies the fixes and re-checks the live Server connection automatically.

### Additional Network Tools
- **`0. Status & Risk`:** Inspect security posture before/after networking, save a baseline snapshot, or **Revert & Secure Computer** cleanly when finished.
- **`3. Ping & Lag (-t)`:** Real-time CMD `-t` style unlimited live ping + DNS resolution timing + SMB `445` + SQL TCP port reachability + bottleneck breakdown.
- **`4. Advanced` & `5. Quick Tools`:** Static IP / NetBIOS configuration, SQL instance static TCP port setup, `hosts` editor, persistent mapped network drives (`Z:`), adapter repair (`Flush DNS`, `Winsock Reset`).

---

## 7. Software Updates, User Login & Admin Panel

- **Updates (`Updates` button in Topbar):**
  - **Installed Setup:** Checks GitHub Releases automatically, downloads updates silently, and shows **Install & Restart** when ready.
  - **Portable `.exe`:** Alerts when a newer version exists on GitHub and downloads the new Portable `.exe` directly with a progress bar.
- **User Login:** Sign in to unlock protected tools (such as **Network Automation**).
- **Admin Panel:**
  - View **Installed Systems** synced with `OfficeCRM` (installed vs portable count, host details, last seen).
  - **Push Update (GitHub):** Select **`Weronics-Office-Suite-Setup-<version>.exe`** (Installed) + **`Weronics-Office-Suite-Portable-<version>.exe`** (Portable), set release folder/tag/notes, and publish directly to `darshanlal123/WeronicsOfiicePublic`.
  - View **Security Audit Log** and **SQL Profiles Vault**.

---

## 8. Troubleshooting Checklist

- **Client PC says "Auto-Detect could not find Server Beacon":** Ensure Weronics is open on the Server PC with **Pairing Beacon Live**, both PCs are on the same LAN/Wi-Fi router (not mobile hotspot isolation), and Windows Firewall on the Server PC is either OFF or has port `45890` / Allow Rules enabled. You can also type the Server IP into **Server IP** on the Client PC and click **Auto-Detect** again.
- **Company Database shows `Missing` next to a database name:** Click **Switch SQL Server / Instance** in Company Database and verify you are connected to the right SQL Server port (e.g., `KVS1,1433` vs `KVS1,1434`). If the database truly isn't restored on that SQL instance yet, restore/attach it via **SQL Server → Databases & Schema**, then click **Refresh**.
- **Crystal Reports throws date conversion error:** Run **Network → `1. Server Setup` / `2. Client Setup`** with **English (United States) · `dd-MMM-yyyy`** checked (or click it under **`5. Quick Tools`**).
