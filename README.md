# 5WhyPro — GitHub-Ready (Correct pages/ Folder)

**Important:** Upload these files/folders at the **repo root** so `pages/` is a **folder**, not a file.

## Deploy
1) GitHub → New repo → Upload all contents of this folder (not the folder itself).
2) Vercel → New Project → Import → Next.js auto-detected → Build: `next build`.
3) (Optional) Add env var: `NEXT_PUBLIC_COMPANY_NAME`.

## Pages
- `/` — Landing
- `/problem-statement` — 5 Whys workflow + Exports
- `/summary` — Executive Summary + PDF
- `/diagnostics` — Confirms pages/ is working
- `/api/health` — `{ status: "ok" }`
