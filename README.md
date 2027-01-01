# KosManager

English | [Bahasa Indonesia](README.id.md)

![Next.js](https://img.shields.io/badge/Next.js-111827?logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?logo=postgresql&logoColor=white)

Boarding house management for owners with one or more properties: rooms, tenants, contracts, invoices, payments and repairs. "Kos" is the Indonesian word for a boarding house, and the interface is in Indonesian.

**[Open the live app](https://kos-management-eight.vercel.app)**

![Concept mockup of the dashboard with sample data](docs/assets/kosmanager-dashboard-preview.svg)

This image is a design mockup, not a screenshot.

## Features

- **Properties and rooms:** room status, tenant profiles and rental applications
- **Contracts:** overlapping contracts for the same room are blocked
- **Billing:** monthly invoices without duplicates, and payments checked by staff
- **Tenant portal:** tenants see their own contract and invoices, upload payment proof and report problems
- **Running costs:** utility meter readings, expenses and repair requests
- **Reports:** income, costs, arrears and occupancy, with CSV export
- **Email:** invitations, password resets and payment reminders through Resend
- **Team access:** roles for owner, manager, finance and staff, with an activity history

The Free plan covers 1 property, 10 rooms and 3 members. Pro removes those limits, and an admin approves upgrades by hand.

## Quick start

You need Node.js 20.9 or newer, and Docker Compose or your own PostgreSQL database.

```bash
git clone https://github.com/sulaksana23/boarding-house-manager.git
cd boarding-house-manager
cp .env.example .env.local
openssl rand -base64 32
```

Put the generated value in `BETTER_AUTH_SECRET` in `.env.local`, then run:

```bash
docker compose up -d db
npm ci
npm run db:migrate
npm run dev
```

Open `http://localhost:3000`, choose **Daftar** (register) and create a workspace. Email, reminders and Vercel setup are covered in the [Indonesian guide](README.id.md).

## Checks

```bash
npm run lint
npm run typecheck
npm test
npm run build
```

GitHub Actions runs these on every change and tests that workspaces can't see each other's data.

## Current limits

- No online payment gateway or automatic bank reconciliation
- No electronic contract signing
- One workspace per account
- Uploaded images are stored in PostgreSQL, so the database and backups grow with them

## Documentation

In Indonesian: [requirements](docs/PRD.md), [architecture](docs/ARCHITECTURE.md) and [flowcharts](docs/FLOWCHART.md).

## License

[MIT](LICENSE)
