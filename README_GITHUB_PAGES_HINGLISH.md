# CSC MANERI — GitHub Pages (100% Free Hosting) Setup

Yeh package **GitHub Pages** par 100% free live karne ke liye tayar hai.
Backend pehle se **Free Google Apps Script** (`Code_v2_4.gs`) par set kar diya gaya hai — Netlify credits ki koi zaroorat nahi hai.

## Step 1: Files Upload Karein
1. Is ZIP ko Extract / Unzip karein.
2. GitHub.com par apna Public repository kholein (jaise `cscmaneri`).
3. **`Add file` → `Upload files`** par click karein.
4. Unzip folder ke andar ki **saari files** (including `index.html`, `sw.js`, `manifest.json`, `CNAME`, `.nojekyll`, `sitemap.xml`, `robots.txt`, aur saari `.png` files) seedha root me upload karein.
5. **`Commit changes`** par click karein.

## Step 2: Free GitHub Pages ON Karein
1. Repo ke **`Settings` → `Pages`** me jayein.
2. **Source:** `Deploy from a branch`
3. **Branch:** `main` | Folder: `/ (root)` → **`Save`**.

## Step 3: Custom Domain `cscmaneri.org` Jodein
`CNAME` file pehle se ZIP me added hai. Bas apne domain provider ke DNS Settings me ye records add karein:

**4 A Records (Host: `@`):**
- `185.199.108.153`
- `185.199.109.153`
- `185.199.110.153`
- `185.199.111.153`

**1 CNAME Record:**
- Host: `www`
- Value: `<aapka-github-username>.github.io`

DNS update hone ke 10–30 minute baad GitHub **Settings → Pages** me **`Enforce HTTPS`** tick kar dein.

## Included Updates (v43)
- Apuni Sarkar (18 services): **₹99 + Suvidha Shulk**
- PAN Card (New & Correction): **₹230 + Suvidha Shulk**
- PVC / All Types ID Card: **₹99 + Suvidha Shulk**
- Owner-only **VLE Portal → 💲 Rate Editor**
- PWA Cache: **`csc-maneri-pwa-v43`**
- Backend: **Free Google Apps Script URL** (zero Netlify credits!)
