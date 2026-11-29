# G Venkata Kiran — Online Resume

A plain, fast, print-friendly static resume website built with HTML and CSS.

## Files
- `index.html` — Resume content, semantic sections, metadata, and lightweight theme/copy controls.
- `styles.css` — Clean typographic layout, dark mode support, mobile responsiveness, and `@media print` rules.

## Preview Locally
Open `index.html` directly in any browser, or run a local static server from this folder:

```powershell
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## Free Hosting Options

### 1. Netlify Drop (Fastest, no Git needed)
1. Go to https://app.netlify.com/drop
2. Drag and drop the `gvkiran-resume` folder onto the page.
3. Get an instant public URL (you can customize the site name in Site Settings).

### 2. GitHub Pages (Great with your existing GitHub account)
1. Create a public repository on GitHub:
   - Use `GVKiran47.github.io` if you want your resume at `https://gvkiran47.github.io`
   - Or use `resume` if you want it at `https://gvkiran47.github.io/resume`
2. Upload `index.html` and `styles.css` (or push via `git`).
3. Go to **Settings -> Pages**, choose branch `main` and folder `/ (root)`, and click **Save**.

### 3. Cloudflare Pages
1. Log in to the Cloudflare dashboard -> **Workers & Pages -> Create -> Pages -> Upload assets**.
2. Upload the `gvkiran-resume` folder to get a `*.pages.dev` URL.
