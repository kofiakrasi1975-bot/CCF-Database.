# CCF Attendance — PWA Setup Guide

## Files in this package
```
index.html    ← Main app
sw.js         ← Service worker (offline support)
manifest.json ← PWA metadata (name, icon, theme)
icon-192.png  ← App icon (Android / Chrome)
icon-512.png  ← App icon (large)
```

---

## Step 1 — Host the files

You need these 5 files served over **HTTPS** (required for PWA install prompts).

### Easiest free options:

**Netlify (recommended — 2 minutes)**
1. Go to https://app.netlify.com/drop
2. Drag the entire `ccf-attendance` folder onto the page
3. Netlify gives you a live HTTPS URL instantly (e.g. `https://abc123.netlify.app`)

**GitHub Pages**
1. Create a new repo on GitHub
2. Upload all 5 files
3. Go to Settings → Pages → Deploy from branch → main
4. Your URL: `https://yourusername.github.io/repo-name`

**Vercel**
1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` inside the folder

---

## Step 2 — Add to Home Screen

### iPhone / iPad (Safari only)
1. Open the site URL in **Safari** (not Chrome)
2. Tap the **Share** button (box with arrow pointing up)
3. Scroll down → tap **"Add to Home Screen"**
4. Name it "CCF Attend" → tap **Add**
5. The red CCF icon appears on your home screen ✓

### Android (Chrome)
1. Open the site URL in **Chrome**
2. Chrome shows a banner: **"Add CCF Attendance to Home Screen"** — tap it
   *OR* tap the ⋮ menu → "Add to Home screen"
3. Tap **Install**
4. The app icon appears on your home screen ✓

---

## Default admin login
- **Username:** `ccfadmin`
- **Password:** `CCF@2024`

Change the password immediately after first login via Admin → Setup → Change Admin Password.

---

## Notes
- All data is stored locally on the device (localStorage). This means each device has its own data. If you want data shared across devices, a backend database would be needed.
- The app works fully offline once loaded.
