# Quevaa

QR-based digital OPD queue management platform for hospitals and clinics.

Live demo: [https://quevaa.vercel.app](https://quevaa.vercel.app)

## Key Features

- **QR Check-In & OTP Verification**: Patients scan a doctor's room QR code (`/check-in/[doctorId]`), verify their mobile number via a 6-digit OTP, and receive a tracking token without installing an app.
- **Live Queue Tracking**: Real-time queue position and wait-time updates at `/track?id={token}` powered by Supabase Realtime with polling fallback.
- **Staff & Doctor Portals**: Dedicated views for receptionists (`/staff/dashboard`, `/staff/select-doctor`) and doctors (`/staff/doctor`) to call next, skip, recall, prioritize, pause, resume, or reset queues.
- **Atomic Token Generation**: PostgreSQL row-level locking via Supabase schema/RPCs (`project/database/schema.sql`) with an in-memory fallback store (`project/lib/mock-store.ts`) when Supabase is not configured.
- **SMS & WhatsApp Notifications**: Supports `mock` console logging or `live` dispatch via Twilio and Meta WhatsApp Cloud API.

## Tech Stack

- **Framework**: Next.js 16.3.5 (App Router), React 19, TypeScript 5
- **Styling**: Tailwind CSS v4
- **Database & Realtime**: Supabase (`@supabase/supabase-js`, `@supabase/ssr`, PostgreSQL)
- **Validation & Utilities**: Zod v4, `nanoid`, `qrcode`, `react-hot-toast`

## Prerequisites

- Node.js 18+ and npm
- Optional: A [Supabase](https://supabase.com) project (the app falls back to an in-memory store if Supabase credentials are omitted)

## Installation & Running

```bash
git clone https://github.com/TheAbhayAlgorithms/quevaa.git
cd quevaa/project
npm install
cp .env.example .env.local
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Available scripts in `project/package.json`:

- `npm run dev` — Start development server
- `npm run build` — Create production build
- `npm run start` — Start production server
- `npm run lint` — Run ESLint

## Environment Variables

Configure these in `project/.env.local` (see `project/.env.example`):

| Variable | Purpose |
| :--- | :--- |
| `NEXT_PUBLIC_APP_URL` | Base application URL (defaults to `http://localhost:3000`) |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anonymous/public key |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase service role key (server-side API routes only) |
| `STAFF_USERNAME` | Staff portal login username |
| `STAFF_EMAIL` | Staff portal login email |
| `STAFF_PASSWORD` | Staff portal login password |
| `NOTIFICATION_MODE` | `mock` (logs to server console) or `live` (sends SMS/WhatsApp) |
| `TWILIO_ACCOUNT_SID` | Twilio account SID for live SMS |
| `TWILIO_AUTH_TOKEN` | Twilio auth token for live SMS |
| `TWILIO_PHONE_NUMBER` | Twilio sender phone number |
| `WHATSAPP_ACCESS_TOKEN` | Meta WhatsApp Cloud API access token |
| `WHATSAPP_PHONE_NUMBER_ID` | Meta WhatsApp Cloud API phone number ID |
| `WHATSAPP_VERIFY_TOKEN` | Webhook verification token for `/api/webhooks/whatsapp` |

## Usage

1. Optional database setup: run `project/database/schema.sql` and `project/database/seed.sql` in the Supabase SQL Editor, and enable Realtime for `queue_sessions` and `queue_entries`.
2. Visit `/staff/login` to sign in using your configured `STAFF_USERNAME`/`STAFF_EMAIL` and `STAFF_PASSWORD`.
3. Open `/staff/select-doctor` or `/staff/dashboard` to view doctor QR codes, or visit `/check-in/[doctorId]` directly to test patient OTP check-in and `/track?id={token}` live tracking.

## Folder Structure

```text
quevaa/
├── package-lock.json
└── project/
    ├── app/
    │   ├── api/                 # Auth, OTP, queue, doctors, notifications, and webhook routes
    │   ├── check-in/[doctorId]/ # Patient QR check-in and OTP flow
    │   ├── staff/               # Login, dashboard, doctor view, and doctor directory
    │   └── track/               # Patient live queue tracker
    ├── components/              # CheckInForm, QueueStatus, StaffControls, QRCodeDisplay
    ├── database/                # PostgreSQL schema.sql and seed.sql
    ├── lib/                     # Queue logic, OTP, notifications, validation, Supabase & mock store
    └── types/                   # Database TypeScript interfaces
```

## Design Decisions & Known Limitations

- **Zero-config fallback**: `project/lib/mock-store.ts` allows local testing without a Supabase instance, though data is in-memory and resets on server restart.
- **No automated test suite**: `project/package.json` includes linting (`npm run lint`) but no unit or end-to-end tests.
- **Staff auth fallback**: `project/app/api/auth/staff-login/route.ts` falls back to default credentials if `STAFF_USERNAME`, `STAFF_EMAIL`, or `STAFF_PASSWORD` are unset; always override these in production.

## Contributing

1. Fork the repository and create a feature branch.
2. Make your changes inside `project/` and run `npm run lint` and `npm run build`.
3. Open a pull request with a clear description of the change.
