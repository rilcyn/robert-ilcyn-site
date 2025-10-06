
# Robert Ilcyn — Personal Website

A single-page site tailored for the Verizon Security Engineering Internship.

## Quick Deploy Options

### A) GitHub Pages (fast & free)
1. **Create a new GitHub repo** named `robert-ilcyn-site` (public).
2. Download `site.zip` from ChatGPT and unzip it locally.
3. Drag **all files** (index.html, styles.css, script.js, assets/) into the repo and **commit**.
4. In the repo, go to **Settings → Pages**.
5. Under **Build and deployment**, set **Source: Deploy from a branch**.
6. Select **Branch: `main`** and **Folder: `/` (root)** → **Save**.
7. Wait ~1 minute; your site will be live at:
   - `https://YOUR_GITHUB_USERNAME.github.io/robert-ilcyn-site`
8. Update your resume QR (if you add one later) to the live URL.

**Updating content:** Edit `index.html` text; swap images inside `assets/images/`; PDFs in `assets/pdfs/`.
Commit and push—Pages auto-updates.

### B) Netlify (one-click, custom URL)
1. Go to **app.netlify.com** and sign in with GitHub.
2. Click **Add new site → Import an existing project**.
3. Choose the repo and leave build settings blank (static site).
4. Click **Deploy**. Netlify assigns a URL like `https://calm-name-1234.netlify.app`.
5. Optional: rename the site in **Site settings → Change site name**.

### C) Vercel
1. Go to **vercel.com**, import the repo.
2. Framework: **Other**. Build command: **None**. Output: **/**.
3. Deploy to get a URL like `https://robert-ilcyn-site.vercel.app`.

## Custom Domain (optional)
1. Buy a domain (e.g., `robertilcyn.com`) on Namecheap/Google Domains.
2. For GitHub Pages: add **A** records to GitHub IPs + a **CNAME** with `YOUR_USERNAME.github.io`.
3. In GitHub repo → **Settings → Pages**, set the **Custom domain**.
4. Commit a `CNAME` file with your domain for stability.

## Notes
- Two source images were in HEIC format; browsers may not display these. Convert to JPG/PNG and place them in `assets/images/`.
- Social preview image is set to `assets/images/28630ead-8034-403a-afb1-647553267782.jpeg`—replace with your preferred headshot if needed.
