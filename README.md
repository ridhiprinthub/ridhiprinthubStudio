# 🎨 RidhiPrintcraft Studio – Deployment Guide

A complete custom merchandise store website – ready to go live!

---

## 📁 File Structure

```
ridhi-printcraft/
├── index.html          ← Main website (your complete store)
├── manifest.json       ← PWA manifest (installable on mobile)
├── robots.txt          ← SEO: tells Google to index your site
├── sitemap.xml         ← SEO: helps Google find your pages
├── netlify.toml        ← Config for Netlify hosting
├── vercel.json         ← Config for Vercel hosting
├── .htaccess           ← Config for Apache/shared hosting
├── assets/
│   ├── images/         ← Place product or banner images here
│   └── icons/
│       ├── icon-192.png  ← App icon (192×192 px) — ADD THIS
│       └── icon-512.png  ← App icon (512×512 px) — ADD THIS
└── README.md           ← This guide
```

---

## 🚀 Hosting Options (Choose One)

### ✅ Option 1 – Netlify (FREE – Recommended for beginners)

1. Go to [netlify.com](https://netlify.com) → Sign up free
2. Click **"Add new site"** → **"Deploy manually"**
3. Drag and drop your entire `ridhi-printcraft` folder
4. Your site is LIVE instantly at a free `.netlify.app` URL
5. To add a custom domain: Site settings → Domain management → Add domain

**Or via GitHub:**
1. Push this folder to a GitHub repo
2. Netlify → "Import from Git" → select your repo → Deploy

---

### ✅ Option 2 – Vercel (FREE)

1. Go to [vercel.com](https://vercel.com) → Sign up free
2. Install Vercel CLI: `npm i -g vercel`
3. Run in this folder: `vercel`
4. Follow the prompts → site goes live in seconds

---

### ✅ Option 3 – Shared Hosting (Hostinger, GoDaddy, Bluehost, etc.)

1. Log in to your hosting cPanel
2. Open **File Manager** → go to `public_html`
3. Upload ALL files from this folder (including `.htaccess`)
4. Make sure `index.html` is in the root of `public_html`
5. Done! Visit your domain

> ⚠️ Make sure to upload the hidden `.htaccess` file too (enable "show hidden files" in File Manager)

---

### ✅ Option 4 – GitHub Pages (FREE)

1. Create a GitHub repo (must be public for free tier)
2. Upload all files to the repo
3. Go to **Settings** → **Pages**
4. Source: `main` branch, `/ (root)` folder → **Save**
5. Your site is live at `https://yourusername.github.io/repo-name/`

---

## ⚙️ Before Going Live – Checklist

### 1. Update Your Domain in Files
Replace `https://yourdomain.com` with your actual domain in:
- [ ] `sitemap.xml` (line 4)
- [ ] `manifest.json` (start_url)
- [ ] `index.html` (og:url and og:image meta tags)

### 2. Add Your App Icons
Create two PNG icons and place them in `assets/icons/`:
- `icon-192.png` → 192×192 pixels
- `icon-512.png` → 512×512 pixels

Use [favicon.io](https://favicon.io) or [realfavicongenerator.net](https://realfavicongenerator.net) to generate them.

### 3. Enable HTTPS/SSL
- Netlify & Vercel: SSL is automatic and free ✅
- Shared hosting: Enable "Let's Encrypt SSL" in cPanel → SSL/TLS
- After enabling, uncomment the HTTPS redirect in `.htaccess`

### 4. Configure Payment Settings on the Website
- Open your live website
- Click **⚙️ Payment Settings** in the nav
- Enter your UPI ID, bank details, WhatsApp number
- Click Save (stored locally in the browser)

### 5. Add Your First Products
- Click **+ Add Product** in the nav
- Fill in product name, category, price, description
- Add photos (upload images)
- Save

---

## 🔍 SEO Tips
- Replace the OG image (`og-cover.jpg`) with a real banner image of your products
- Submit your `sitemap.xml` to [Google Search Console](https://search.google.com/search-console)
- Verify your domain in Google Search Console for faster indexing

---

## 📱 WhatsApp Order Integration
The site automatically sends order details to your WhatsApp. To set it up:
1. Click ⚙️ Payment Settings
2. Enter your WhatsApp number (with country code, e.g. `919876543210`)
3. Customers will get a "Confirm on WhatsApp" button after ordering

---

## 🆘 Need Help?
- Netlify docs: https://docs.netlify.com
- Vercel docs: https://vercel.com/docs
- GitHub Pages docs: https://pages.github.com

---

© 2026 RidhiPrintcraft Studio
