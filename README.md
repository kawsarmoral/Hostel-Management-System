# HostelNova Ultimate — Hostel Management Suite

A long-form, responsive hostel operations dashboard with a multi-role demo sign-in experience, designed for GitHub Pages and portfolio/academic demonstrations.

## Modules and features
- **Role-based demo sign-in:** Admin, Warden and Resident demo accounts.
- **Operations overview:** residents, bed occupancy, fees, dues, daily attendance, complaints and visitor summary.
- **Resident directory:** resident profile, contact, room, fee, joining date and status.
- **Rooms & beds:** blocks, room type, capacity, occupancy, availability and rates.
- **Finance & payments:** monthly payment ledger with paid, due and partial states.
- **Attendance:** daily presence, check-in/check-out and status.
- **Leave requests:** application dates, reasons and pending/approved/rejected status.
- **Complaints/helpdesk:** category, priority and issue progress.
- **Visitor register:** visitor details, host, purpose, visit time and check-in status.
- **Inventory & assets:** quantity, category, condition and location.
- **Staff management:** role, phone, shift and status.
- **Notice board:** hostel announcements.
- **Reports & exports:** operational summary, JSON full backup and resident CSV export.
- **Settings:** demo hostel identity and deployment guidance.
- Responsive desktop/mobile layout and browser LocalStorage persistence.

## Demo accounts
| Role | Username | Password |
|---|---|---|
| Administrator | `admin` | `Nova@2026` |
| Warden | `warden` | `Warden@2026` |
| Resident | `resident` | `Resident@2026` |

**Important:** These are demonstration-only client-side credentials. The current UI does not enforce full role-specific permissions; do not treat it as secure authentication.

## Technology
HTML5 · CSS3 · Vanilla JavaScript · LocalStorage · GitHub Pages

## Project structure
```text
HostelNova-Ultimate/
├── index.html
├── style.css
├── app.js
├── README.md
├── DESCRIPTION.txt
├── CONFIGURATION.txt
└── .nojekyll
```

## Run locally
Extract the ZIP and open `index.html` in a modern browser. No npm, build command or local server is required.

## Deploy to GitHub Pages
1. Create a GitHub repository.
2. Upload the contents of this folder to the repository root.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/(root)`, then Save.
5. Wait for GitHub Pages to publish your URL.

Example URL format: https://kawsarmoral.github.io/Hostel-Management-System/

## Configuration
See `CONFIGURATION.txt` for the places to enter your own project owner name, contact email, GitHub username, repository name and custom domain.

## Static-hosting limitations and security
GitHub Pages serves static files. It does not provide server-side authentication, a database, private API keys, or cross-device synchronization. Demo data is stored in the current browser's localStorage. Demo credentials are visible in `app.js` and can be inspected or bypassed; they are only for a classroom demonstration. Do not store real resident personal data, passwords, financial records, identity documents, or security logs here.

For real use, connect a secure backend/database and implement server-side authentication, role permissions, password hashing, validation, backups, audit logs and privacy controls. A custom domain can be configured in GitHub Pages after you own/register it.

## Suggested next-stage integrations
Secure cloud database, separate resident self-service portal, online payment gateway, receipt PDF generation, QR visitor passes, SMS/email alerts, meal plans, maintenance schedules, payroll, biometric attendance and audit trail.

## License
Educational and portfolio demonstration use.
