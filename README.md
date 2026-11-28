# Bank Management System

Secure enterprise banking workspace prototype with a responsive dashboard, task queue, sample accounts,
loan applications, simulated transfers, transaction history, and reports.

## Run
```bash
git clone <your-repo-url> && cd bank-management-system
cp .env.example .env        # edit values
npm start                   # builds src/env.js from .env and serves on http://localhost:3000
```
In Windows PowerShell, use `npm.cmd start` if script execution policy blocks `npm`.
No build tools needed: open `index.html` directly also works (uses `src/env.js`).

## Structure
```
.env.example            environment template (commit)   | .env  real values (git-ignored)
scripts/build-env.js    turns public .env values into src/env.js (secrets are never exported)
src/config.js           typed config from env
src/components/         SystemBanner, Navbar, Sidebar, TaskCard
src/data/tasks.js       sample banking tasks
src/styles/main.css     design tokens + responsive layout
```

## Demo functionality

Use the sidebar to switch between Dashboard, Tasks, Accounts, Loans, Transactions, Reports, and Settings.
Create tasks, update their status, submit sample loan applications, and transfer funds between demo accounts.
Changes are saved in browser local storage and can be removed from Settings. The application uses sample
data only; it has no live banking connection, authentication, payment processing, or backend persistence.

## System banner
Priority order: offline > maintenance window > upcoming maintenance > custom `BANNER_MESSAGE` > non-production notice.
Set `BANNER_MAINTENANCE_START/END` (ISO dates) in `.env` to test.

## Roadmap
Auth & roles, accounts/transactions API, attachments, real-time updates, AI document assistant.
