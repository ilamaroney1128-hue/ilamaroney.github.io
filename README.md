# The Black Cat Bakery: Mock Business Website

A static website for a specialty bakery and catering business (French and East Asian baked goods). It is plain HTML and CSS with no build step, so it works on GitHub Pages as it is.

## Files
- `index.html`: home page
- `about.html`: owner, experience, education, skills, certification
- `services.html`: menu, pricing, add-ons, allergen policy
- `testimonials.html`: testimonials, certification, sample past orders
- `contact.html`: order and quote request form, phone, email, social links
- `style.css`: all colors, fonts, and layout (colors are at the top of the file)
- `images/`: photos, logos, and illustrations
- `.nojekyll`: tells GitHub Pages to serve the files exactly as they are

## Publish on GitHub Pages

**Option A: upload in the browser (no Git needed)**
1. Sign in at github.com and click **New repository**. Name it, for example, `black-cat-bakery`, set it to **Public**, and click **Create repository**.
2. On the new repo page, click **uploading an existing file**.
3. Drag in everything from this folder: all `.html` files, `style.css`, `.nojekyll`, `README.md`, and the whole `images` folder. Keep `index.html` at the top level, not inside another folder. Click **Commit changes**.
4. Go to **Settings > Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then click **Save**.
5. Wait one to two minutes. Your site will be live at `https://YOUR-USERNAME.github.io/black-cat-bakery/`.

**Option B: Git command line**
```
git init
git add .
git commit -m "Add Black Cat Bakery website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/black-cat-bakery.git
git push -u origin main
```
Then turn on Pages in **Settings > Pages** as in step 4 above.

## Before you submit
- **Contact form:** it will not send messages until it has a real form ID. Create a free form at formspree.io, then replace `YOUR_FORM_ID` in `contact.html`.
- **Email address:** `events@theblackcatbakery.example` is a placeholder. Replace it in every `.html` file (it appears in each footer and on `contact.html`).
- **Links:** after publishing, open every page and click the nav, the footer, and the social links.

## Fonts
Headings and body use Segoe UI (headings at weight 600, Semibold), which is built into Windows. Mac and phone visitors automatically see Open Sans, loaded from Google Fonts.
