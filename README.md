# UntamedCreativ Portfolio

Static portfolio for Augustine Favour (no build step, no frameworks).

## Files

- `index.html` — public portfolio (reads `data.json`, hash routing: `#`, `#works`, `#about`, `#sandbox`, `#contact`, `#<project-slug>`).
- `data.json` — single source of truth for projects, sandbox entries, testimonials, and site copy.
- `admin/index.html` — static CMS editor (open locally or at `/admin/` on your deployed site).
- `images/` — project images (`<slug>-cover.jpg` and `<slug>-1.jpg`, `<slug>-2.jpg`, etc., compressed under 500 KB).
- `404.html` — custom not-found page for unknown URL paths on Vercel.

## Managing projects with the CMS

1. Open `admin/index.html` (or `https://your-site.vercel.app/admin/`).
2. Edit **Projects**, **Sandbox**, **Testimonials**, or **Site Info**.
   - Changes auto-save as a draft in your browser.
   - Uploading images automatically resizes and compresses them under **500 KB** (JPEG or WebP).
   - Click **Preview draft** in the top bar to see changes on the real portfolio before publishing.
3. Publish your changes:
   - **Desktop (Chrome / Edge):** Click **Connect repo folder**, select this folder, then click **Save all to folder**. It writes `data.json` and compressed images into `images/` directly.
   - **Phone / Safari / GitHub web UI:** Open **Save & Publish**, download `data.json` (or copy JSON) and any new compressed images, then upload/replace them on GitHub.
4. Commit on GitHub. Vercel automatically redeploys in under a minute.

## Adding images manually

Drop compressed images (< 500 KB) into `images/` named:
- `<slug>-cover.jpg` (homepage sliding strip)
- `<slug>-1.jpg`, `<slug>-2.jpg`, `<slug>-3.jpg` (project page)

Example slugs: `the-spot`, `the-eatery-lagos`, `standard-tekniks`, `altedesk`.
