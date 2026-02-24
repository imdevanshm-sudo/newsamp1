# London House Static Site

Static multi-page website for London House Salon & Academy. Ready for hosting on Netlify, Vercel, GitHub Pages, Cloudflare Pages, or any static web server.

## Pages
- `index.html` — Homepage
- `services.html` — Service Menu
- `academy.html` — The Academy
- `booking.html` — Booking Portal
- `admin.html` — Admin Dashboard (mock UI)
- `404.html` — Custom Not Found page

## Run locally
```bash
python3 -m http.server 8080
```
Open: http://localhost:8080

## Deploy

### Netlify
1. Drag and drop this folder into [Netlify Deploys](https://app.netlify.com/drop)
2. Or connect your Git repo — Netlify will detect the static site automatically

### Vercel
1. Import project from Git or run `vercel` in this folder
2. Framework: Other | Output: `.` (root)

### GitHub Pages
1. Push to a GitHub repo
2. Settings → Pages → Source: Deploy from branch
3. Branch: main, folder: / (root)

### Cloudflare Pages
1. Connect repo or upload folder
2. Build command: (leave empty) | Build output: `.`

## Files for hosting
- `vercel.json` — Vercel config
- `netlify.toml` — Netlify config  
- `robots.txt` — Search engine directives
- `sitemap.xml` — Update URLs with your domain before deploy

## Notes
- Static HTML with Tailwind via CDN — no build step required
