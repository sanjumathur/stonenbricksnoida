# Stone N Bricks Pvt. Ltd. — Luxury Real Estate Website

Production-ready, SEO-optimized website for **Stone N Bricks Pvt. Ltd.** (ATS Bouquet, Block-A, 519, Sector 132, Noida Expressway) with **14 UP-RERA verified projects** (including all 6 Noida Sector 168 societies), interactive EMI & UP Stamp Duty Estimator, 3-property Shortlist Compare, and live **Google Sheets Lead Backend** compatible with both **Cloudflare Pages** and **Netlify**.

## Repository Structure

```text
├── index.html                   # Main SEO-optimized frontend (14 projects, FAQs, JSON-LD Schema)
├── assets/                      # Optimized web images & official Stone N Bricks logo
├── functions/api/lead.js        # Cloudflare Pages serverless backend (/api/lead)
├── netlify/functions/lead.js    # Netlify serverless backend (auto-mapped via netlify.toml)
├── google-apps-script/Code.gs   # Google Sheets database webhook script
├── _headers                     # Cloudflare Pages security & cache headers
├── netlify.toml                 # Netlify redirects & security headers
├── robots.txt                   # Search engine crawl rules
└── sitemap.xml                  # XML sitemap for Google Search Console
```

## Quick Free Deployment (5 Minutes)

### 1. Setup Google Sheet Database
1. Create a new Google Sheet (e.g., `Stone N Bricks Leads`).
2. Open **Extensions → Apps Script**, paste `google-apps-script/Code.gs`, and save.
3. Click **Deploy → New deployment → Web app**:
   - **Execute as:** `Me`
   - **Who has access:** `Anyone`
4. Copy the generated **Web App URL**.

### 2. Push to GitHub
Create a free private GitHub repository and push all files in this folder:
```bash
git init
git add .
git commit -m "Initial commit: Stone N Bricks website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/stone-n-bricks-website.git
git push -u origin main
```

### 3. Deploy Free on Cloudflare Pages (Recommended)
1. Open [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages → Create → Pages → Connect to Git**.
2. Select your repository. Leave **Build command** blank and set **Build output directory** to `/`.
3. After deploy, go to **Settings → Variables and Secrets** and add:
   - Name: `GOOGLE_SHEET_WEBHOOK`
   - Value: *(paste your Apps Script Web App URL)*
4. Trigger a redeploy and connect your custom domain under **Custom domains**.

### 4. Alternative: Deploy Free on Netlify
1. Open [Netlify](https://app.netlify.com/) → **Add new site → Import from Git**.
2. Select your repository (uses `netlify.toml` automatically).
3. Go to **Site configuration → Environment variables** and add `GOOGLE_SHEET_WEBHOOK`.

### 5. Domain & Google Search Console Note
Before going live on a custom domain other than `stonenbricks.in`, replace `https://stonenbricks.in` in `index.html`, `robots.txt`, and `sitemap.xml` with your exact domain, then submit `sitemap.xml` in Google Search Console.
