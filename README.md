# CeleVenus Staff Leave Portal

A single-page staff leave application & balance tracker for CeleVenus Wellness & Aesthetic Clinic.

## What's in this folder
- `index.html` — the entire app (HTML/CSS/JS, self-contained, logo embedded)
- `vercel.json` — tells Vercel this is a static site

## ⚠️ Important: storage will NOT work on Vercel as-is

The app currently uses `window.storage`, which **only exists inside Claude.ai's
artifact viewer**. Once deployed on Vercel (a normal website, outside Claude.ai),
that API won't be there — the app will still load and work for each visit, but
**leave balances and requests will reset every time the page is refreshed**, since
there's no real backend to save to.

To make data persist properly on Vercel, you have two options:

1. **Quick fix (recommended for 8 people):** Ask Claude to swap the storage layer
   to use a free hosted database (e.g. Supabase, Firebase, or a simple JSON file
   on a service like JSONBin/Vercel KV). This keeps everything else the same —
   just the save/load functions change.
2. **Simplest fix (no backend):** Ask Claude to switch it to `localStorage` —
   data stays saved on each person's own browser/device, but won't sync between
   devices (e.g. if Wendy applies from her phone, Linda won't see it on her laptop
   unless they're on the same browser).

Let Claude know which you'd prefer before staff start using it daily on Vercel.

## How to deploy (GitHub → Vercel)

### 1. Push this folder to GitHub
```bash
cd celevenus-leave-portal
git init
git add .
git commit -m "Initial commit: CeleVenus staff leave portal"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/celevenus-leave-portal.git
git push -u origin main
```
(Create the empty repo on GitHub first at github.com/new — don't initialize it with a README there, since this folder already has one.)

### 2. Import into Vercel
1. Go to https://vercel.com/new
2. Click **"Import Git Repository"** and select `celevenus-leave-portal`
3. Framework Preset: choose **"Other"** (it's a static HTML site, no build step needed)
4. Leave build/output settings blank — click **Deploy**
5. Vercel will give you a live URL like `celevenus-leave-portal.vercel.app`

### 3. (Optional) Custom domain
In your Vercel project → Settings → Domains, you can point a subdomain like
`leave.celevenus.com.sg` to this deployment if you want a branded link for staff.

## Default login passwords
| Name | Password |
|---|---|
| Linda Kang (Admin) | `Linda2026` |
| Li Hong | `LiHong2026` |
| Wendy Lian | `Wendy2026` |
| Tan Yen Sia | `YenSia2026` |
| Agnes Koh | `Agnes2026` |
| Yunie Lim | `Yunie2026` |
| Shelly Koo | `Shelly2026` |
| Hazel Chua | `Hazel2026` |

Everyone should change their password after first login (Staff view → "Change My
Password"). Linda can reset anyone's password from the Admin → Team & Balances →
Staff Passwords panel.
