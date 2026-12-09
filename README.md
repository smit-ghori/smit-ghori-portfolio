# Smit Ghori — Data Engineer & ML Developer Portfolio

Static zero-build portfolio built with Tailwind CSS, HTML5 `<canvas>` volumetric lighting & particle animations, cursor-reactive physics, and vanilla JavaScript.

## Structure
- `index.html` — Main portfolio page
- `assets/edited.jpeg` — Hero portrait image
- `assets/resumes/` — Role-specific PDF resumes (Data Engineer, Data Analyst, Machine Learning)
- `vercel.json` / `netlify.toml` / `.nojekyll` / `robots.txt` — Hosting configuration and security headers

## Run Locally
Open `index.html` with an internet connection (for Tailwind CSS CDN and Google Fonts), or serve the folder locally:
```bash
python -m http.server 8080
```

## Deploy
This folder requires **no build step** (`build command`: none, `output directory`: `.`). Keep `assets/` alongside `index.html`:

- **Vercel**: Run `npx vercel --prod` inside this folder, or import the repository in Vercel with Framework Preset = `Other`.
- **Netlify**: Drag and drop the `smit_ghori_portfolio` folder into [Netlify Drop](https://app.netlify.com/drop), or connect the repo (`netlify.toml` is preconfigured).
- **GitHub Pages**: Push this folder's contents to a GitHub repository and enable **Settings → Pages → Deploy from branch (`main` / `root`)** (`.nojekyll` is included).
