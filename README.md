# BursarBook

A full-stack school fee tracking app for bursars and headteachers. Built with Next.js (App Router), TypeScript, Tailwind CSS, and PostgreSQL (Drizzle ORM).

## What it does
- **Add students** with class, guardian phone, and term fees (tuition / boarding / uniform-exam).
- **Record installments** (cash, bank deposit slip, MoMo transaction ID) — balance updates automatically.
- **In-kind payments** — convert maize/beans/firewood (kg × UGX/kg) into a fee credit.
- **Instant SMS receipts** — every payment logs an SMS to the parent showing amount paid and remaining balance (demo gateway; plug in Africa's Talking/Twilio in `src/lib/sms.ts`).
- **Offline mode + auto-sync** — record payments/students with no network; changes queue on-device and sync automatically when coverage returns (idempotent, no duplicates).
- **Gate-check / defaulter list** — class-by-class cleared vs outstanding, bulk reminders, and a printable PDF report.
- **Auth** — session sign-in for bursar/headteacher. Demo accounts are seeded on first run.

## Demo logins
- Bursar: `bursar@stkizito.ac.ug` / `demo1234`
- Headteacher: `head@stkizito.ac.ug` / `demo1234`

## Run locally
1. Install deps:
   ```bash
   npm install
   ```
2. Set up your database URL:
   ```bash
   cp .env.example .env
   # edit .env with your PostgreSQL connection string
   ```
3. Push the schema:
   ```bash
   npx drizzle-kit push
   ```
4. Start the dev server:
   ```bash
   npm run dev
   ```
   Open http://localhost:3000. The app auto-seeds demo data on first load.

## Deploy (permanent URL for phones / APK)
1. Push this repo to GitHub.
2. Create a free Postgres database (Neon or Supabase) and copy its connection string.
3. Deploy on Vercel and set the environment variable:
   - `DATABASE_URL` = your Postgres connection string
4. Vercel gives you a permanent URL (e.g. `https://your-school.vercel.app`).

## Install on a phone (PWA)
Open the deployed URL in Chrome on Android → menu (⋮) → **Install app**. (The app includes a web manifest + icons + service worker.)

## Make an APK
Once deployed to a permanent HTTPS URL:
1. Go to https://www.pwabuilder.com
2. Enter your deployed URL → **Package for store** → **Android**
3. Download the generated Android package (APK for sideload testing, AAB for Play Store).

> Note: this is a server-backed web app (Next.js + Postgres). The APK is a wrapper around your hosted URL, so the backend must stay deployed.

## Tech
- Next.js 16 (App Router) + React 19 + TypeScript
- Tailwind CSS v4
- PostgreSQL + Drizzle ORM
- Auth: scrypt-hashed passwords + httpOnly session cookie
- SMS: demo gateway (swap in a real provider in `src/lib/sms.ts`)
