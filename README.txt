AARON VUONG PORTFOLIO - SITE FOLDER

What's inside
  index.html   the whole site (about 50 KB)
  assets/      all images, the icons, and the social preview image

How to put it online (Netlify, the easiest)
  1. Go to app.netlify.com and sign in.
  2. Drag this whole folder (index.html and assets together) onto the deploy area.
  3. Open the temporary address it gives you and check everything works.
  4. Site settings > Domain management > Add a custom domain, then follow the DNS steps.

Cloudflare Pages, Vercel and GitHub Pages also work the same way: upload the folder, keep index.html at the top level.

Before you launch
  - Share image: in index.html, change
        content="assets/social-preview.jpg"
    to your full address, for example
        content="https://yourname.com/assets/social-preview.jpg"
    Social apps need the full address to show the preview.
  - The 3D objects use a library loaded from cdnjs.cloudflare.com, so the site needs an internet connection to show them.
  - Don't test by double-clicking index.html. Some browsers block the sketch animation when a page is opened from a file. Test on the host, or run "python3 -m http.server" inside this folder and open http://localhost:8000
  - Keep the folder structure exactly as it is. If you move or rename anything in assets/, the images will break.
