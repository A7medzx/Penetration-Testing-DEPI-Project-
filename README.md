# LinkUp: Web Application & API Penetration Testing Target

A polished, Facebook-inspired social media application called **LinkUp** built from scratch using Node.js, Express, and SQLite. LinkUp is specifically designed as an intentionally vulnerable training ground for local web application and API penetration testing practice.

The app features a three-column social layout, fictional member profiles and timelines, photo posts, 24-hour stories, interactive comments, likes, saves, follows, global search, and creator tools. All member accounts, posts, stories, and photographs are fictional mock data.

---

## Safety & Containment Boundary

LinkUp is built strictly for **local educational practice**:

- **Strict Localhost Binding**: The application server binds exclusively to `127.0.0.1` (`HOST = '127.0.0.1'`). It never binds to `0.0.0.0` and will not accept connections from external devices.
- **Contained SSRF**: Link preview and URL inspection route strictly through an in-process mock service (`http://mock.internal/*`). The application never initiates real outbound network requests. External domains are rejected.
- **Contained Path Traversal & LFI**: File operations resolve within a virtual, in-memory catalog (`mockVirtualFiles`). Real host files and system directories are never accessed.
- **Simulated Command Injection**: The media optimizer parses shell separators (`;`, `&`, `|`) and simulates shell responses in memory. It never spawns real operating system child processes.
- **In-Memory File Uploads**: Uploaded files and attachments are stored volatilely in memory (`multer.memoryStorage()`) with a 5 MB cap. Uploaded files are never written to host disk and disappear upon server restart.
- **Local SQLite Database**: Synthetic accounts, posts, comments, follows, and stories persist locally in `data/lab.sqlite` (ignored by Git). Deleting `data/lab.sqlite` automatically reseeds fresh fictional data on the next start.

---

## Requirements & Quick Start

### Requirements
- **Node.js**: Version 22.5.0 or newer (uses the built-in `node:sqlite` module)
- **npm**: Standard package manager

### Run Locally

1. From this repository directory, install dependencies:
   ```powershell
   npm install
   ```

2. Start the application:
   ```powershell
   npm start
   ```

3. Open your browser and navigate to:
   ```
   http://127.0.0.1:3000
   ```

4. To stop the server, press `Ctrl+C`.

---

## Demo Accounts

The database comes pre-seeded with 6 fictional profiles:

| Username | Password | Role | Display Name | Profile Bio / Focus |
| :--- | :--- | :--- | :--- | :--- |
| `alice` | `alice123` | member | Alice Chen | UI/UX Designer, neighborhood walks, succulents  |
| `bob` | `bob123` | member | Bob Rivera | Specialty coffee roaster, weekend camper |
| `nour` | `nour123` | member | Nour Hassan | Architectural photographer, old novels, sunsets  |
| `omar` | `omar123` | member | Omar Saleh | Artisanal bakery reviewer, amateur baker  |
| `maya` | `maya123` | member | Maya Farouk | Historic architecture, vinyl records, acoustic playlists  |
| `admin` | `admin123` | admin | Morgan Lane | Community Host · System Administrator with confidential privileges  |

> **Tip**: You can also register a brand new account directly from the Sign In dialog.

---


## Database Reset

To reset all data back to the clean seed state:
1. Stop the application server (`Ctrl+C`).
2. Delete the database file:
   ```powershell
   Remove-Item data\lab.sqlite
   ```
3. Start the server again (`npm start`). The database and seed profiles will be recreated automatically.
