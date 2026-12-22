# Web Development Laboratory — Unit-Wise Practicals (Set C)

**University:** Rungta International Skills University, Bhilai  
**School:** School of Computer Science and Engineering  
**Course:** Web Development: HTML, CSS, and JavaScript (`RU-100-01-00002-V2`)  
**Student:** Purva Soni ([github.com/purwasoni4-tech](https://github.com/purwasoni4-tech))

---

## Project Structure

```text
web-dev-lab/
├── index.html                  # Lab landing page linking all 5 practicals
├── practical1.html             # Practical 1: Personal Profile Webpage (HTML5)
├── practical2.html             # Practical 2: College Fest Information Page (HTML5 + Audio)
├── practical3.html             # Practical 3: Product Showcase Webpage (CSS Grid)
├── practical4.html             # Practical 4: Interactive Student Marks Calculator (JS)
├── css/
│   ├── practical3.css          # External stylesheet for Practical 3
│   └── practical4.css          # Stylesheet for Practical 4
├── js/
│   └── practical4.js           # JavaScript logic for Practical 4
├── images/                     # Images used across Practicals 1–3
├── media/
│   └── fest-anthem.wav         # Playable HTML5 audio clip for Practical 2
└── practical5-portfolio/       # Practical 5: Standalone deployable portfolio
    ├── index.html
    ├── css/
    │   └── style.css
    ├── js/
    │   └── script.js
    └── images/
```

---

## Before Submitting

- Replace the placeholder email `purwasoni4@example.com` in `practical1.html`, `practical2.html`, and `practical5-portfolio/index.html` with your preferred email address.
- Update the school/board year or scores in `practical1.html` if needed.

---

## How to Upload to GitHub (No Git Required)

1. Go to [https://github.com/new](https://github.com/new) signed in as `purwasoni4-tech`.
2. Create a **Public** repository named `web-dev-lab`.
3. Click **uploading an existing file** on the new repository page.
4. Drag and drop the entire contents of the `web-dev-lab` folder (all HTML files and the `css`, `js`, `images`, `media`, and `practical5-portfolio` folders).
5. Click **Commit changes**.

Your public GitHub links for the teacher will be:

- **Practical 1:** `https://github.com/purwasoni4-tech/web-dev-lab/blob/main/practical1.html`
- **Practical 2:** `https://github.com/purwasoni4-tech/web-dev-lab/blob/main/practical2.html`
- **Practical 3:** `https://github.com/purwasoni4-tech/web-dev-lab/blob/main/practical3.html`
- **Practical 4:** `https://github.com/purwasoni4-tech/web-dev-lab/blob/main/practical4.html`
- **Practical 5:** `https://github.com/purwasoni4-tech/web-dev-lab/tree/main/practical5-portfolio`

---

## How to Deploy Live (Practical 5)

### Option A: GitHub Pages (Fastest)
1. Open your `web-dev-lab` repo → **Settings** → **Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
3. Wait ~1 minute. Your live URLs will be:
   - Lab Index: `https://purwasoni4-tech.github.io/web-dev-lab/`
   - Portfolio (Practical 5): `https://purwasoni4-tech.github.io/web-dev-lab/practical5-portfolio/`

### Option B: Netlify or Vercel
1. Sign in to [Netlify](https://app.netlify.com/) or [Vercel](https://vercel.com/) with GitHub.
2. Import the `purwasoni4-tech/web-dev-lab` repository.
3. For deploying only the portfolio, set **Root Directory / Base Directory** to `practical5-portfolio` (leave build command empty).
4. Click **Deploy** and verify all pages, images, nav links, and mobile responsiveness on the live URL.
