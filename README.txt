HP Climate-Livelihood Digital Twin - static website
====================================================
Built to match the visual mockup PDF (all 45 pages, same layout/colors).

How to run:
  Just open index.html in any browser. No server or build step needed.
  (Or run: python3 -m http.server  inside this folder and open http://localhost:8000)

Entry points:
  index.html            -> cover page ("Enter system" goes to sitemap)
  login.html            -> admin/verifier login (Sign in -> role landing)
  volunteer-login.html  -> volunteer login (Sign in -> volunteer hub)
  dashboard.html        -> admin Himachal overall dashboard

All 45 pages are linked through the sidebar, sitemap.html and inventory.html.
Pure HTML + one shared CSS file (assets/styles.css). Maps and charts are inline SVG/CSS.
