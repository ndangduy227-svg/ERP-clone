# Viet-ERP PM Demo

This repository is a slim deployable copy of the `apps/PM` module from
[`nclamvn/Viet-ERP`](https://github.com/nclamvn/Viet-ERP).

It is intended as a quick UI and architecture study demo for the Project
Management module. The app can run without Supabase credentials; when env vars
are missing, it falls back to offline demo/sample data.

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Demo accounts

Use the quick-login buttons on the login screen, or these credentials:

- `admin@demo.rtr.local` / `demo`
- `pm@demo.rtr.local` / `demo`
- `engineer@demo.rtr.local` / `demo`
- `viewer@demo.rtr.local` / `demo`

## Vercel

Import the repository as a Vite app:

- Build command: `npm run build`
- Output directory: `dist`
- Environment variables: optional for demo mode

The included `vercel.json` already defines the SPA rewrite to `index.html`.
